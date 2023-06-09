# 一个Dome
&nbsp;&nbsp;&nbsp;&nbsp;本文意在探究Spring框架是如何解决循环依赖问题，由于Spring源码分支众多，纷繁复杂，所以本文在跟踪源码前，先手写一个最接近Spring源码的解决循环依赖的demo，看懂了此demo，再去看Spring解决循环依赖的源码，会事半功倍，一马平川；<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;在阐述demo前，我们先分别从类图和代码两个层面解释下什么叫循环依赖问题
![循环依赖图](https://github.com/RegularExpressions/spring/assets/26507020/36a20061-4020-4055-a1c1-cb75b86a947c)
&nbsp;&nbsp;&nbsp;&nbsp;上图所示三种循环依赖的情况，我们取第二种来进行剖析，我们知道，Spring启动时会对托管的Bean进行实例化和属性注入，假设Spring需要加载名称为A的**Bean**，我们称之为**BeanA**；同样的，Spring还需加载名称为B的**Bean**，我们称之为**BeanB**；到此为止还没有问题，但假如在**BeanA**中有一个字段为**BeanB**，**BeanB**中也有一个字段**BeanA**，即上图情况2。代码如下：
```java
@Component
public class InstanceA {
	@Autowired
	private InstanceB instanceB;

	private String proxyFlag;

	public void setProxyFlag(String proxyFlag) {
		this.proxyFlag = proxyFlag;
	}

	public InstanceA(){
		System.out.println("A创建了");
	}
}
```
```java
@Component
@Component
public class InstanceB {
	@Autowired
	private InstanceA instanceA;

	public InstanceB(){
		System.out.println("B创建了");
	}

}
```
&nbsp;&nbsp;&nbsp;&nbsp;Spring要想加载**BeanA**，就需要给**BeanA**字段进行自动注入，也就要对**BeanA**中字段instanceB进行赋值，instanceB是一个类，也就是对instanceB需要进行对象创建，进行instanceB的Bean加载，我们称之为**加载BeanB**；同理，要想**加载BeanB**，就要对**BeanB**的自动instanceA进行赋值，也即需要**加载BeanA**；发现了没，Spring想要加载**BeanA**，需要先加载**BeanB**;Spring想要加载**BeanB**时，又需要先加载**BeanA**。至此，Spring若对其默认不处理的话，就会在启动时陷入无限递归，最终导致JVM栈溢出，所以你也可以将**Spring的循环依赖问题**看成时解决此情景下的**无限递归问题**。<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;上文我们阐述了**Spring的循环依赖问题是什么?**,那么，Spring如何解决这一问题的呢？我们可以先看如下demo:
```java
/**
	 * 一级缓存，存储成熟态Bean(以及完成实例化，初始化，属性赋值的bean)
	 */
	private static final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);

	/**
	 * 二级缓存，存储不成熟态的Bean（此类Bean以及实例化，但可能未初始化和属性赋值）
	 */
	private static final Map<String, Object> earlySingletonObjects = new HashMap<>(16);

        /**
	 * 三级缓存，存储不成熟态的钩子方法，此钩子方法可能会返回原Bean，可能会返回原Bean的代理
	 */
	private static final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);

	private static final Map<String, Object> earlyProxyReferences = new ConcurrentHashMap<>(16);

        /**
         *  用于判断是否发生循环依赖的标志
         */
	private static final Set<String> singletonsCurrentlyInCreation =
			Collections.newSetFromMap(new ConcurrentHashMap<>(16));

        public static void main(String[] args) throws ClassNotFoundException {
		String beanName = "cn.study.beans.InstanceA";
		Object bean = getBean(beanName);
		System.out.println(111);
	}

        public static Object getBean(String beanName) throws ClassNotFoundException {
		Object resultBean;

		//优先从缓存中获取Bean
		Object bean = getSingleton(beanName);

		if (bean != null) {
			resultBean = bean;
		} else {
			resultBean = getSingleton(beanName, () -> {
				try {
					return createBean(beanName, null, null);
				} catch (BeansException ex) {
					// Explicitly remove instance from singleton cache: It might have been put there
					// eagerly by the creation process, to allow for circular reference resolution.
					// Also remove any beans that received a temporary reference to the bean.
//				destroySingleton(beanName);
					throw ex;
				} catch (ClassNotFoundException | InstantiationException | IllegalAccessException e) {
					throw new RuntimeException(e);
				}
			});
		}
		return resultBean;

	}

          private static Object getSingleton(String beanName, ObjectFactory<?> singletonFactory) {
		synchronized (singletonObjects) {
			Object singletonObject = singletonObjects.get(beanName);
			if (singletonObject == null) {
				boolean newSingleton = false;
				//打上正在创建的标记
				singletonsCurrentlyInCreation.add(beanName);
				try {
					/**
					 * 回调钩子方法，也就是getBean(beanName) 方法下的
					 * () -> {
					 *     try {
					 * 		return createBean(beanName, null, null);
					 *        }
					 * 	catch (BeansException ex) {
					 *
					 *        }
					 * }
					 * 模块
					 */

					singletonObject = singletonFactory.getObject();
					newSingleton = true;
				} catch (IllegalStateException ex) {

				}
				//创建成熟态bean完成，加入一级缓存
				if (newSingleton) {
					addSingleton(beanName, singletonObject);
				}
			}
			return singletonObject;
		}
	}

        private static void addSingleton(String beanName, Object singletonObject) {
		synchronized (singletonObjects) {
			//放入一级缓存
			singletonObjects.put(beanName, singletonObject);
			//移除三级缓存
			singletonFactories.remove(beanName);
			//移除二级缓存
			earlySingletonObjects.remove(beanName);
		}
	}

          private static Object getSingleton(String beanName) {
		return getSingleton(beanName, true);
	 }

	private static Object getSingleton(String beanName, boolean allowEarlyReference) {
		//检查一级缓存中是否存在beanName对应的Bean
		Object singletonObject = singletonObjects.get(beanName);
		//检查是否发生了循环依赖
		if (singletonObject == null && singletonsCurrentlyInCreation.contains(beanName)) {
			//检查二级缓存中是否存在对应Bean && allowEarlyReference
			singletonObject = earlySingletonObjects.get(beanName);
			if (singletonObject == null && allowEarlyReference) {
				//加锁
				synchronized (singletonObjects) {
					//再检查一次 一级缓存中 是否存在对应Bean，加锁后的双重校验
					singletonObject = singletonObjects.get(beanName);
					if (singletonObject == null) {
						//再检查一次 二级缓存中 是否存在对应Bean，加锁后的双重校验
						singletonObject = earlySingletonObjects.get(beanName);
						if (singletonObject == null) {
							//上述检查均通过，确实需要调用三级缓存中的 获取Bean对象（或者Bean 对象的代理）的钩子方法
							ObjectFactory<?> singletonFactory = singletonFactories.get(beanName);
							if (singletonFactory != null) {
								//调用三级缓存中的 获取Bean对象（或者Bean 对象的代理）的钩子方法
								singletonObject = singletonFactory.getObject();
								//放入二级缓存
								earlySingletonObjects.put(beanName, singletonObject);
								//从三级缓存中移除
								singletonFactories.remove(beanName);
							}
						}
					}
				}
			}
		}
		return singletonObject;
	}

	private static Object createBean(String beanName, RootBeanDefinition mbd, @Nullable Object[] args) throws ClassNotFoundException, InstantiationException, IllegalAccessException {
		//创建Bean对象
		Class<?> beanClass = Class.forName(beanName);
		Object beanInstance = beanClass.newInstance();
		boolean earlySingletonExposure = singletonsCurrentlyInCreation.contains(beanName);
		//暴露早期Bean对象
		if (earlySingletonExposure) {
			//将一系列SmartInstantiationAwareBeanPostProcessor扩展点方法注册到三级缓存中
			//以便后续调用
			addSingletonFactory(beanName, () -> getEarlyBeanReference(beanName, beanInstance));
		}

		//自动填充Bean属性
		Field[] declaredFields = beanClass.getDeclaredFields();
		for (Field declaredField : declaredFields) {
			// 从属性上拿到@Autowired
			Autowired annotation = declaredField.getAnnotation(Autowired.class);
			declaredField.setAccessible(true);
			// 说明属性上面有@Autowired
			if (annotation != null) {
				Class<?> type = declaredField.getType();
				//递归调用获取Bean流程
				Object propertyBean = getBean(type.getName());
				//自动注入
				declaredField.set(beanInstance, propertyBean);

			}
		}

		//初始化
		Object exposedObject = beanInstance;
		if (earlySingletonExposure) {
			//存在循环依赖，优先从缓存获取对象
			Object earlySingletonReference = getSingleton(beanName, false);
			if (earlySingletonReference != null) {
				exposedObject = earlySingletonReference;
			}

		}
		return exposedObject;
	}

	private static Object getEarlyBeanReference(String beanName, Object beanInstance) {
		//创建代理逻辑,这里简单模拟下,InstanceA 需要返回代理对象
		earlyProxyReferences.put(beanName, beanInstance);
		JdkProxyBeanPostProcessor beanPostProcessor = new JdkProxyBeanPostProcessor();
		return beanPostProcessor.getEarlyBeanReference(beanInstance, beanName);

	}

	private static void addSingletonFactory(String beanName, ObjectFactory<?> singletonFactory) {
		synchronized (singletonObjects) {
			if (!singletonObjects.containsKey(beanName)) {
				//加入三级缓存
				singletonFactories.put(beanName, singletonFactory);
				//移除二级缓存
				earlySingletonObjects.remove(beanName);
			}
		}
	}

```

```java
    public class JdkProxyBeanPostProcessor implements SmartInstantiationAwareBeanPostProcessor {

	@Override
	public Object getEarlyBeanReference(Object bean, String beanName) throws BeansException {
		// 假设B 被切点命中 需要创建代理
		if(bean instanceof InstanceA/*判断是不是被增强的类，是不是需要创建动态代理*/) {
			InstanceA instanceA = (InstanceA) bean;
			instanceA.setProxyFlag("我是代理");
		}
		return bean;
	}
}
```
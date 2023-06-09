# 一个Dome
&nbsp;&nbsp;&nbsp;&nbsp;本文意在探究Spring框架是如何解决循环依赖问题，由于Spring源码分支众多，纷繁复杂，所以本文在跟踪源码前，先手写一个最接近Spring源码的解决循环依赖的demo，看懂了此demo，再去看Spring解决循环依赖的源码，会事半功倍，一马平川；<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;在阐述demo前，我们先分别从类图和代码两个层面解释下什么叫循环依赖问题

1. 集合类：

   1. List 
   2. Map 
   3. HashMap

2. 并发集合类

   1. ArrayBlockingQueue
   2. LinkedBlockingQueue
   3. 并发HashMap
      1. HashMap并发问题的理解

3. 常用的集合工具类

   1. Arrays
   2. Collections
   3. apache-commons
   4. guava的Joiner Strings Lists Maps等
   5. JDK8的Stream
   6. lambda表达式
      1. 函数式接口：只包含一个方法的接口

4. 异常

   1. Exception Error RumtimeException区别

      1. Error 和 Exception 都是继承 Throwable 类，它们体现 Java 设计者在对异常的不同情况所进行的分类处理，在 Java 中只有 Throwable 类的实例才能被 try/catch 捕获或者声明抛出。

         Error 在大多数情况下代表程序出现了致命并且不可恢复的错误，它们大多都是不可预测的错误，不需要也不能捕获和抛出，例如常见的 OutOfMemeryError，StackOverFlowError，还有本文提到的 NoClassDefFoundError，他们都是 Error 的子类

         Exception 属于程序错误，大多是人为编码所导致的，它们大多都可以预测，也可以通过程序处理让程序正常流程，所以是需要进行捕获（try/catch）或者声明抛出（throw）的，Exception 还分两种情况，可检查异常 checked exception（编译期异常），非检查异常 unchecked exception（运行期异常）

   2. NoClassDefFoundError ClassNotFoundException 区别

      1. NoClassDefFoundError 是一种 Error，Error 在大多数情况下代表无法从程序中恢复的致命错误，产生的原因在于 JVM 或者 ClassLoader 在运行时类加载器在 classpath 下找不到需要的类定义（编译期是可以正常找到的，所以和 ClassNotFoundException 不同的是这是一个运行期的 Error），这个时候虚拟机就会抛出 NoClassDefFoundError，通常造成该 ERROR 的原因是打包过程中漏掉了部分类，或者 jar 包出现损坏或篡改，对应的 Class 在 classpath 中不可用等等原因
      2. ClassNotFoundException 是属于 Exception 的运行时异常，大多是可以从代码中恢复的异常类型，导致该异常的原因大多是因为使用 Class.forName() 方法动态的加载类信息，但是这个类在类路径中并没有被找到，那么就会在运行时抛出 ClassNotFoundException

# JVM

### 内存模型

### 垃圾回收

详解JVM内存模型

JVM内存结构

1. 程序计数器：当前线程所执行的字节码的行号指示器，用于记录正在执行的虚拟机字节指令地址，线程私有。

2. Java虚拟栈：存放基本数据类型、对象的引用、方法出口等，线程私有。

3. Native方法栈：和虚拟栈相似，只不过它服务于Native方法，线程私有。

4. Java堆：java内存最大的一块，所有对象实例、数组都存放在java堆，GC回收的地方，线程共享。

5. 方法区：存放已被加载的类信息、常量、静态变量、即时编译器编译后的代码数据等。（即永久带），回收目标主要是常量池的回收和类型的卸载，各线程共享

### 类加载机制

1. 双亲委派

### 垃圾回收器

垃圾回收算法

### 常用JVM调优参数

# 多线程

### 多线程实现方式

1. Runable
2. Callable
3. Thread

### 线程池

1. 线程池参数
2. 拒绝策略
3. 限流
   1. 信号量
4. 线程池大小的设计
5. JDK8 并发流的并发大小的设计

### 常用同步工具类

1. CyclicBarrier（栅栏）
2. CountDownLatch（闭锁）
3. Semaphore（信号量）
4. FutureTask
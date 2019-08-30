* 1.java应用程序的main函数是一个线程，是被JVM启动的时候调用，线程的名字叫main
* 2.实现一个线程必须创建Thread实例，并且调用start方法
* 3.在JVM启动后，实际上有多个线程，都是至少有一个非守护线程
* 4.当你调用一个线程start方法的时候，此时至少有2个线程，一个调用你的线程，还有一个执行run方法的线程
* 5.线程的生命周期分为new,runnable,running,block,termate.

* 1.创建线程对象Thread，默认有一个线程名，以Thread-开头，从0开始计数 构造函数 Thread()
* Thread-0
* Thread-1
* Thread-2
* ...
* 2.如果在构造Thread的时候没有传递Runnable或者没有复写Thread的run方法，该Thread不会调用任何东西，如果传递了Runnable接口的实例，或者复写了Thread的run方法，则会执行该方法的逻辑单元（逻辑代码）
* 3.如果构造线程对象时未传入ThreadGroup，Thread会默认获取父线程的ThreadGroup作为该线程的ThreadGroup，此时子线程和父线程将会在同一个threadGroup中
* 4.构造Thread的时候传入stackSize代表着该线程占用的stack大小，如果没有指定stackSize的大小，默认是0，0代表会忽略该参数，该参数会被JNI函数去使用。注意：该参数在在一些平台有效，在一些平台无效


# the difference of sleep and wait
* 1.sleep is the method of Thread ,but the wait is the method of object
* 2.sleep will not release the object monitor (Lock),but the wait will be release the monitor and add to the Object  monitor waiting queue
* 3.use sleep not depend on the monitor ,but wait need
* 4.The sleep method not need be wakeup, but wait need.(wait(10))


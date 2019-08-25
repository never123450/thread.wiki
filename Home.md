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


1.java应用程序的main函数是一个线程，是被JVM启动的时候调用，线程的名字叫main
2.实现一个线程必须创建Thread实例，并且调用start方法
3.在JVM启动后，实际上有多个线程，都是至少有一个非守护线程
4.当你调用一个线程start方法的时候，此时至少有2个线程，一个调用你的线程，还有一个执行run方法的线程
5.线程的生命周期分为new,runnable,running,block,termate.

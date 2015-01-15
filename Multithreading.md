########### Threads memory consumption ####################


It is very important to avoid any confusion between thread stack size and Java memory retention. The thread stack size is a special memory space used by the JVM to store each method call. When a thread calls method A, it “pushes” the call onto the stack. If method A calls method B, it gets also pushed onto the stack. Once the method execution completes, the call is “popped” off the stack.

The Java objects created as a result of such thread method calls are allocated on the Java heap space. Increasing the thread stack size will definitely not have any effect. Tuning of the thread stack size is normally required when dealing with java.lang.stackoverflowerror or OutOfMemoryError: unable to create new native thread problems.



![JVM memory management for stack and heap](http://a3ab771892fd198a96736e50.javacodegeeks.netdna-cdn.com/wp-content/uploads/2012/12/Java_thread_stack_vs_java_heap.png)



######### What is Thread in java #############

A thread is a lightweight sub process, a smallest unit of processing. It is a separate path of execution.

Threads are independent, if there occurs exception in one thread, it doesn't affect other threads. It shares a common memory area.


![Thread and Process Relation](http://www.javatpoint.com/images/multithreading.JPG)

As shown in the above figure, thread is executed inside the process. There is context-switching between the threads. There can be multiple processes inside the OS and one process can have multiple threads.
Note: At a time one thread is executed only.



############  Life cycle of thread ###############

The life cycle of the thread in java is controlled by JVM. The java thread states are as follows:

i)New: The thread is in new state if you create an instance of Thread class but before the invocation of start() method. 

ii)Runnable: The thread is in runnable state after invocation of start() method, but the thread scheduler has not selected it to be the running thread. 


![Life cycle of thread](http://www.javatpoint.com/images/threadstates.jpg)



iii)Running: The thread is in running state if the thread scheduler has selected it. 

iv)Non-Runnable (Blocked): This is the state when the thread is still alive, but is currently not eligible to run. 

v)Terminated: A thread is in terminated or dead state when its run() method exits. 

############## Thread Priority ##############

Every Java thread has a priority that helps the operating system determine the order in which threads are scheduled.

Java thread priorities are in the range between **MIN_PRIORITY (a constant of 1) and MAX_PRIORITY (a constant of 10). By default, every thread is given priority NORM_PRIORITY (a constant of 5)**.

Threads with higher priority are more important to a program and should be allocated processor time before lower-priority threads. However, thread priorities cannot guarantee the order in which threads execute and very much platform dependentant.

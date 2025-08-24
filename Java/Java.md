## Java 8
* What are functional interfaces?
  * Functional interfaces only have one method, and can be used in conjuntion with lambdas
* What are lambdas?
  * Like anonymous functions, they allow implementation of functional interfaces directly without creating a class
* What is the Streams API used for? What is the difference between intermediate and terminal operations? Can you provide examples?


# Threads

* What is multi-threading?
  * Handling multiple threads / paths of execution in your program.
* In what ways can you create a thread?
  * By extending the `Thread` Class or by implementing the `Runnable` Interface. You must call `Thread`'s `.start()` method to start it as a new thread of execution.
* Lifecycle of a thread
  * When created, in NEW state.
  * When `.start()` is called, it goes to RUNNABLE state.
  * When `.run()` is called, goes to RUNNING state.
  * If `.sleep()` or `.wait()` is called, will go to WAITING.
  * If dependent on another thread to release a lock, it will go to BLOCKED state.
  * When finished executing, will be in TERMINATED state and cannot be restarted.
* What is deadlock?
  * When two or more threads are waiting on locks held by the others, such that no thread can execute
* What is `synchronized` keyword?
  * Only allowing one thread access to the method or variable at a time - enforces thread-safety


# Reflections API

* What is Reflection API?
  * The first component of the Reflection API is the mechanism used to fetch information about a class. This mechanism is built into the class named Class. The special class Class is the universal type for the meta information that describes objects within the Java system. Class loaders in the Java system return objects of type Class. Up until now the three most interesting methods in this class were:
  * `.forName()`, which would load a class of a given name, using the current class loader
  * `.getName()`, which would return the name of the class as a String object,which was useful for identifying object references by their class name
  * `.newInstance()`, which would invoke the null constructor on the class (if it exists) and return you an object instance of that class of object
  * To these three useful methods the Reflection API adds some additional methods to class Class. These are as follows:
  * `getConstructor`, `getConstructors`, `getDeclaredConstructor`
  * `getMethod`, `getMethods`, `getDeclaredMethods`
  * `getField`, `getFields`, `getDeclaredFields`
  * `getSuperclass`
  * `getInterfaces`
  * `getDeclaredClasses`
  

## Logback
* What is an advantage to using a logging library?
  * Allows you to set logging thresholds
* What is logback?
  * Logging library for Java
* What are the logging levels of logback?
  * TRACE, DEBUG, INFO, WARN, ERROR, FATAL


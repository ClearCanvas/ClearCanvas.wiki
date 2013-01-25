<!-- Name: SingletonImplementation -->
<!-- Version: 1 -->
<!-- Last-Modified: 2007/10/16 17:46:34 -->
<!-- Author: jonathan -->

## Singleton Implementation in C#


A good MSDN [article](http://msdn2.microsoft.com/en-us/library/ms998558.aspx) regarding thread-safe implementation of the Singleton pattern.  Key points made in this article:

1. Static initialization is preferred over explicit lazy initialization. Using static initialization, the CLR will ensure that the singleton is initialized only once, and only when actually required.

2. If you choose to implement explicity lazy initialization, you must use the double-checked locking pattern, and use the volatile keyword.

*Additional Comments (from Stewart):*

 * The Singleton design pattern is often overused (I am very guilty here, but itâ€™s true nonetheless).  Singleton classes can lock you in to a certain type of behaviour and cause unnecessary coupling between classes (see http://www-128.ibm.com/developerworks/webservices/library/co-single.html).

 * it is good practice to make the Singleton instanceâ€™s instantiation thread-safe, however whatâ€™s even more critical is whether or not the Singleton class itself is thread-safe.  Most classes are not designed for multi-threaded use (at least not intentionally) because developers donâ€™t typically think about it at design time, so any attempt to use them in a multi-threaded environment would likely fail miserably.  When designing a Singleton class, a great deal of thought should go into whether or not this class will be used from multiple threads.  In fact, I would argue that any Singleton class should be thread-safe â€“ another reason not to use the pattern unless youâ€™re willing to spend the extra time developing/testing it to make sure it works in a multi-threaded application.

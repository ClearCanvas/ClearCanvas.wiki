<!-- Name: ThreadSynchronization -->
<!-- Version: 1 -->
<!-- Last-Modified: 2007/09/27 11:08:32 -->
<!-- Author: jonathan -->
## Thread Synchronization - Mutex vs. Read-Write locks

The "simple" analysis of the problem of thread synchronization is often stated as follows (let's call it Axiom 1): 

_Axiom 1: "If a resource may be accessed by more than one thread, then access to that resource must be synchronized."_ 

What is missing from that analysis is the effect that synchronization may have on performance, and how best to synchronize access so as to minimize performance degradation.  For example, a server application is often designed using an apartment-threaded model, where each request to the server is serviced by a different thread.  Ideally each thread services its request oblivious to the existence of other threads servicing other requests.  But what if the worker threads need to access a shared resource, such as a cache?  In that case, access to the cache must be synchronized, meaning that while one thread is accessing the cache, other threads that need to access the cache are blocked.   It is easy to imagine how this may degrade the performance of the server by limiting throughput.

Here's an example of a typical implementation using the C# lock keyword for synchronization:



    public static class Cache
    
    {
       private static Dictionary<string, string> _map = new Dictionary<string, string>();
    
       public static string Get(string key)
       {
          lock(_map)
          {
             return _map[key];
          }
       }
    
       public static void Put(string key, string value)
       {
          lock(_map)
          {
             _map[key] = value;
          }
       }
    }

In the above example (let's call it the "naive" approach), the Cache.Get and Cache.Put methods may be safely accessed by many threads.  However, this implementation may have an unnecessarily detrimental effect on performance.  Why?

(Aside: you may be asking yourself, as I did, instead of writing this Cache class, why don't we just have a thread-safe Dictionary class -- wouldn't that just solve everything?  See this [article](http://blogs.msdn.com/bclteam/archive/2005/03/15/396399.aspx) for why synchronized collections are not generally a good idea, and why the SyncRoot property that was present on all collections in .NET 1.0 was not added to the generic collections in .NET 2.0.)

## Mutex Locks

The C# lock keyword used in the above code is a mutually exclusive ("mutex") lock, meaning that only one thread may access the cache at a time, regardless of whether it is doing a Get or a Put operation.  But there is really no reason why multiple threads should not be able to read from the cache at the same time.

_Axiom 2: "Immutable objects are inherently thread-safe"_

An object that has no mutators (setters or other methods that modify its internal state) is inherently thread-safe without any synchronization.  Since the object cannot be modified, it can be freely accessed by multiple threads without the need for any locking at all.  Now a Dictionary is not immutable, however, the MSDN docs say something to the effect of "This class is safe for use by multiple readers as long as it is not modified".  In other words, axiom 2 applies to the Dictionary during any interval of time in which it is not modified.  As long as no threads are calling Put, then any number of threads should be able to call Get concurrently.  However, a mutex lock does not allow for this, and is therefore unnecessarily restrictive.

## Read-Write Locks

.NET provides the System.Threading.ReaderWriterLock explicitly for this type of situation.  The basic principle is as follows: the ReaderWriterLock allows a thread to obtain either a read-lock or a write-lock, depending on what type of operation it intends to perform on the shared resource.  Read-locks are shared, while write-locks are exclusive.  As long as no thread requests a write-lock, all threads requesting read-lock will be granted concurrent access to the resource.  However, when a thread requests a write-lock, all other threads, including reader threads, will block until the writer thread has releases the write lock.  See this [article](http://msdn.microsoft.com/msdnmag/issues/05/02/BasicInstincts/) for a more in-depth discussion.

In theory, modifying the implementation of the Cache class to use a ReaderWriterLock, using a read-lock inside of Get and a write-lock inside of Put, would give the Cache much better performance than the mutex lock, especially in situations where readers greatly outnumber writers.

In practice however, there is a problem.  The ReaderWriterLock itself has far more overhead than the mutex lock.  The general consensus in the blogosphere is that the System.Threading.ReaderWriterLock is rather poorly implemented, and is between 4-8 times slower than the mutex lock.  A number of alternate [implementations](http://blogs.msdn.com/vancem/archive/2006/03/28/563180.aspx) have sprung up on the net, however they are still generally slower than the mutex lock.

Given these trade-offs, how does one decide whether to use a read-write lock of some kind, or a mutex lock?  

The [debate](http://www.interact-sw.co.uk/iangblog/2004/04/26/rwlockvsmonitor) is lively, but the consensus seems to be that it depends on 2 things: the ratio of readers to writers, and the duration for which locks are held relative to the total processing time.  If locks tend to be held for very short durations (as in the above code), then the cost of mutex locking is probably lower than the cost of using the ReaderWriterLock.  So the "naive" implementation is probably ok.

Jeffrey Richter [argues](http://msdn.microsoft.com/msdnmag/issues/06/06/ConcurrentAffairs/default.aspx) that choice of locking strategy is really a performance tuning decision rather than a design-time decision, and that you really can't know ahead of time which locking strategy will perform best until you deploy the application in the field.  For this reason, he advocates a pluggable locking strategy, and provides a PowerThreading library that offers exactly that.  

The only thing I don't like about Richter's design is that it does not seem to support recursion (although he suggests this support could be added easily).  In contrast, both the C# lock and the .NET ReaderWriterLock support recursion (i.e. the same thread can aquire the lock multiple times without blocking on itself) and I think this feature is too important to live without.

Regardless of which kind of locking strategy you choose, thinking about synchronization problems in terms of readers and writers is helpful. Axiom 1 is a coarse-grained and rather simplistic way of thinking about thread synchronization.  When performance matters, it is better to think in terms of readers and writers, and to ask yourself whether any objects can be redesigned to be entirely immutable, or at least immutable under certain constraints (e.g. immutable as long as method X is never called).  This type of thinking allows for more nuanced reasoning about thread synchronization issues, and simplifies the process of writing thread-safe code.

 1. All interop classes must be private, and all methods must be internal. In addition a private constructor should be provided to prevent instantiation.
 1. When accessing a property within its own class, use the "this" prefix.
```
    class MyClass
    {
      ...
      ...
        public int MyMethod
        {
            return this.MyField * 2;
        }
    }
```
 1. Events should be wrapped with event accessors
```
    class MyClass
    {
        private event EventHandler _myEvent;

        public event EventHandler MyEvent
        {
            add { _myEvent += value; }
            remove { _myEvent -= value; }
        }
    }
```
 1. Methods prefaced with "On", such as "!OnImageDisplayedEvent" should only be used for event handlers, and not virtual functions.
 1. All counting properties should have a Count suffix, rather than using "Num", or "!NumberOf", etc. For example, use '''!ExamCount''' rather than '''!NumberOfExams'''.

Important Things to Consider
----------------------------

 1. Be careful when you write Intialize() methods in classes that are intended to be called from the constructor.  For example, X.Initialize() '''must''' be declared private. If it is visible to class Y, then there is the possibility of class Y overriding it which can lead to all kinds of unpredictable  behaviour, given that Y is also overriding the constructor. In general, make everything private, and only grant access to something on the outside if necessary.
```
    class X
    {
        public X()
        {
            Initialize();
        }
    }

    class Y : X
    {
        public Y(...)
               :base(...)
        {
        }
    }
```
 1. Exception handling: Only catch an exception if you will actually handle the exception and do something meaningful with it. As a rule of thumb, this means an exception should not be caught unless the "catcher" is willing to take responsibility for dealing with the cause of the exception.  It should propagate up the stack until a caller can responsibility for it.  The '''exception''' to the rule of thumb is that exceptions should be caught within event handlers - in a sense, event handlers are topmost levels.  See [wiki:ExceptionHandling Exception Handling Best Practices] for a more in-depth treatment of the subject.

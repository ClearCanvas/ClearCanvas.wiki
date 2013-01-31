<!-- Name: ExceptionHandling -->
<!-- Version: 3 -->
<!-- Last-Modified: 2007/10/06 23:33:10 -->
<!-- Author: norman -->
## Origins of the concept of an Exception

Exceptions go hand-in-hand with modular programming. They promote encapsulation and re-usability of modules by decoupling the acknowledgement of an exceptional condition from the action taken in response to that condition.

Exceptions are typically used to communicate information about an exceptional condition across module/layer/API boundaries (there is little use for intra-module exceptions).

   User ----------->  module A  -----------------> module B  ---------------> module C


If we think of modules as service providers and consumers (e.g. B consumes the services provided by C, A consumes the services provided by B, and the user consumes the services provided by A), then we can say that exceptions allow the provider of a service to notify the consumer of an exceptional condition, while deferring to the consumer the responsibility of deciding what action to take. Note that exceptions flow in the direction opposite the flow of command.

It is important to understand that **an exception is not an error** - only the receiver of the exception can decide whether a particular exception constitutes an error within a given context.  When a module is faced with an exception, in order to decide what action to take, it must consider the role that it plays as a service provider. For example, when an exception is thrown from C to B, B cannot decide how to handle the exception without considering its role as a service provider to A. Depending on the contract defined between B and A, B may decide to pass the exception on to A, or B may decide that it can fully handle the exception and continue without A having any knowledge of the exception occurring.

## What makes exception programming tricky?

 * **Weak contracts**: unlike parameters and return values, exceptions are not part of the method signature and this makes it necessary to rely heavily on documentation and/or trial and error for knowledge of which exceptions may occur.
 * Ambiguity regarding the **meaning of an exception** in a given context: does the exception represent a truly exceptional condition (henceforth referred to as a legitimate exception), or is it the result of a programming mistake? Some exception types fall distinctly into one category or another: for example, a NullReferenceException always represents a programming mistake, whereas a TimeoutException is essentially always a legitimate exception. Others (e.g. FileNotFoundException) are not so black and white.
 * Knowing **when to take responsibility** for an exception: One might think that it is always better to err on the side of caution (e.g. "defensive" programming) and add more exception handling, but this is sometimes counterproductive.

These ideas are explored further in the following examples.


Example 1:



    bool H()
    {
    	try
    	{
    		return J();
    	}
    	catch(Exception e)
    	{
    		return false;
    	}
    }
    

Although there are certainly situations in which this code is sensible, it is sometimes a misguided attempt at defensive programming: the author figures it is safer to return false then to let an exception go unhandled, which will likely result in a crash.  But this defeats the purpose of the exception, which was to indicate a state *outside* of the valid range of return values (true or false in this case).  If J throws a legitimate exception, then most likely, we want H to propagate that exception upward to communicate to the caller that something unexpected has occurred. Conversely, if J throws an exception due to a programming mistake, this implementation of H simply masks the defect. It would have been better in this case to let unexpected exceptions go unhandled. 

Example 2:



    
    IList<Foo> foos;
    try
    {
       foos = FooRepository.GetAllFoos();
    }
    catch (Exception)
    {
       foos = new List<Foo>();
    }
    

This is another example of masking a potential problem. The exceptional circumstance is not communicated in any way to the consumer of this service.  Whether or not this is acceptable depends on the expectations of the consumer of this service (e.g. the contract between this service and its consumers), but in most scenarios this would not be acceptable.

The following examples illustrate that other types of condition-checking are subject to the same types of ambiguities:

Example 3:



    void F() 
    {
        var x = G();
        if(x != null)
        {
            // use x
        }
    }
    

Again, the question that must be asked is: what does it mean if G returns null?  If G is known to possibly return null, and the meaning of null is well-defined with respect to G, then this code is sensible.  However, it is sometimes the case that the author doesn't actually know whether G may return null, and has no idea what a null return value would even mean (the weak contract problem), but nonetheless believes that s/he is practicing defensive programming by checking for null, preventing the application from crashing at all costs.  But this is actually counter-productive, because it simply is not possible to write code that _correctly_ deals with a null return value without knowing what the null value means, and hence the "defended" code is no more _correct _than the "un-defended" code would have been. While the defensive null check has prevented the application from crashing immediately, the inability to deal meaningfully with the null case means that most likely, the application is now in an inconsistent state (since F has not done whatever it was intended to do) and a crash would probably have been a more desirable outcome. It would have been preferable to skip the null check altogether and allow a NullReferenceException to crash the program at the point of failure.

But the "defended" version of the code is actually worse, for a couple of reasons:
* It clutters the code with unnecessary control flow.
* It suggests to readers of the code that G may return null when in fact it doesn't (this is akin to starting a rumour), and pretty soon anyone who writes code that calls G is checking the return value.

In summary, do not check for null unless the meaning of null is known with respect to G. If you are unsure whether or not G might return null, find out, and find out what "null" means for G.

## Communicating Exceptions to the User

Since exceptions cannot be directly thrown to users, they must be translated into a log message or a user-interface event (e.g. message box). However, it is crucial that this be done at the highest possible level - module A in the above diagram. It would not make sense for module B to show a message box in response to some error condition, as this deprives module A of the possibility of successfully handling and recovering from the error condition.



## ExceptionHandler class

 * ClearCanvas.Desktop defines a utility class called ExceptionHandler
 * in spite of the name, it is not an all-purpose exception handler, rather it has the specific purpose of handling exceptions at the UI boundary, converting them to UI events
 * purpose is to ensure that all exceptions of a given type are reported in the same way across the desktop application
 * supports a simple policy model, where policy is selected based on the type of exception (a more sophisticated implementation would probably allow for named policies, so that different policies for the same type of exception could be created for use in different scenarios)
 * there may be some cases where the policy for a given type is not applicable - intent is to cover 90% of cases - special cases can always be handled by writing explicit handling code thereby overriding the policy

Examples:



    try
    {
        FacilitySummaryComponent component
            = new FacilitySummaryComponent();
    
        _workspace = ApplicationComponent.LaunchAsWorkspace(
            this.Context.DesktopWindow,
            component,
            SR.TitleFacilities,
            delegate(IApplicationComponent c) { _workspace = null; });
    
    }
    catch (Exception e)
    {
        // could not launch component
        ExceptionHandler.Report(e, this.Context.DesktopWindow);
    }
    

The above code shows the ExceptionHandler being used to report to the user an exception that prevented the application component from launching.  Although catching the base Exception class runs counter to general best-practices, it is acceptable in this case because the policy model of the ExceptionHandler ensures that exception-specific behaviour is executed, and because we are executing at the UI boundary where we have already decided that there is nothing that can be done about the exception other than to alert the user.

The following shows an example of a class that implements an exception policy:



    [ExtensionOf(typeof(ExceptionPolicyExtensionPoint))]
    [ExceptionPolicyFor(typeof(RequestValidationException))]
    public class RequestValidationExceptionPolicy : IExceptionPolicy
    {
        public void Handle(Exception e, IExceptionHandlingContext context)
        {
            // only log this if debugging
            context.Log(e, LogLevel.Debug);
    
            // report to user
            context.ShowMessageBox(e.Message, true);
        }
    }
    

The policy is for exceptions of type RequestValidationException.  The policy is given access to an exception handling context which provides the policy Handle method with a set of possible actions to take.  This particular policy logs the exception at Debug level, and displays the exception's Message to the user.  The use of the policy model to report this type of exception throughout the application ensures that the same actions are taken regardless of where the exception occurs.
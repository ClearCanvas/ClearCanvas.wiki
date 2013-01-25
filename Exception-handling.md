<!-- Name: ExceptionHandling -->
<!-- Version: 3 -->
<!-- Last-Modified: 2007/10/06 23:33:10 -->
<!-- Author: norman -->
## Exception Handling

## Origins of the concept of an Exception

 * exceptions go hand-in-hand with modular programming
 * promote encapsulation and reusability of modules by decoupling the acknowledgement of an exceptional condition from the action taken in response to that condition
 * exceptions are typically used to communicate across module/layer/API boundaries (little use for intra-module exceptions)
 * modules can be thought of as service providers and consumers: B consumes the services provided by C, A consumes the services provided by B, and the user may be considered the top-level consumer
 * exceptions allow the provider of a service to notify the consumer of an exceptional condition, while deferring to the consumer the responsibility of deciding what action to take
 * note that exceptions, like events, flow (dashed line) in the direction opposite the flow of command (solid line)
 * an exception is not by definition an error - only the receiver of the exception can decide whether a particular exception should be considered an â€œerrorâ€
 * when a module is faced with an exception, in order to decide what action to take, it must consider the role that it plays as a service provider â€“ e.g. when an exception is thrown from C to B, B cannot really decide how to handle the exception without considering its role as a service provider to A. Depending on the contract defined between B and A, B may decide to pass the exception on to A, or B may decide that it can fully handle the exception and continue without A having any knowledge


## What makes exception programming tricky?

 * weak contracts: unlike parameters and return values, exceptions are not part of the method signature â€“ this makes it necessary to rely heavily on documentation and/or trial and error for knowledge of which exceptions may occur
 * ambiguity regarding the meaning of the exception in a given context: does the exception represent a truly exceptional condition (henceforth referred to as a legitimate exception), or is it merely the result of a programming defect?
 * Some exception types fall distinctly into one category or another: for example, a NullReferenceException always represents a programming defect, whereas a TimeoutException is essentially always legitimate
 * Other scenarios are not so black and white, and interpretation of the exception depends upon being able to make reasonable assumptions as to the preconditions for execution of a given piece of code
 * e.g. FileNotFoundException -- need to think about preconditions: is the file expected to always exist?  If so, then a FileNotFoundException represents a program defect, but if there is a possibility the file may not exist, then a FileNotFoundException is a legitimate exception
 * another way to ask this question: if the exception were preventable, whose responsibility would it be to prevent it? Is it under the control of the program, or is it influenced by factors beyond the control of the program?
 * One might think that it is always better to err on the side of caution (e.g. "defensive" programming), to assume less about the preconditions and therefore add more exception handling, but this is sometimes counterproductive, as shown in the following examples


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
    

Although there are situations in which this code is sensible, often it is a misguided attempt at defensive programming: the author figures it is safer to return false then to let an exception go unhandled.  But this defeats the purpose of the exception, which was intended to indicate a state outside of the valid range of return values (true or false in this case).  If J throws a legitimate exception, then most likely, we want H to propagate that exception upward to communicate to the caller that something unexpected has occurred. Conversely, if J throws an exception due to a program defect, this implementation of H simply masks the defect.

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
    

This is another example of potential defect masking. The exceptional circumstance is not communicated in any way to the consumer of this service.  Whether or not this is acceptable depends on the expectations of the consumer of this service (e.g. the contract between this service and its consumers), but in most scenarios this would not be acceptable.  In order to improve this code, the first thing to realize is that catching class Exception is generally a bad idea, because there is no way to distinguish between legitimate exceptions and software-defect exceptions.  Only legitimate exceptions need to be explicitly handled by the code - software-defect exceptions should generally not be handled, because we want the application to crash (hopefully during testing!) and alert developers to the defect.  So the question that must be asked of this code is: what possibilities exist for generating a legitimate exception, and what sub-types of Exception those be?  The code can then take explicit action to deal with the legitimately exceptional scenarios.

The following examples, while not strictly â€œexceptionâ€ handling, illustrate that other types of condition-checking are subject to the same types of ambiguities:

Example 3:



    void F() 
    {
        var x = G();
        if(x != null)
        {
            // use x
        }
    }
    

Again, the question that must be asked is: what does it mean if G returns null?  If G is known to possibly return null, and the meaning of null is well-defined with respect to G, then this code is sensible.  However, it is often the case that the author doesn't actually know whether G may return null, and has no idea what a null return value would even mean (the weak contract problem), but nonetheless believes that he is practicing defensive programming by checking for null, preventing the application from crashing at all costs.  But this is actually counter-productive and detracts from code quality.  Why?

a) It clutters the code with unnecessary control flow,
b) It suggests to readers of the code that G may return null when in fact it shouldn't (this is akin to starting a rumour -- pretty soon everyone is checking the return value of G)
c) There is no â€œelseâ€ clause â€“ if G were to unexpectedly return null, F simply collapses to a no-op.

The last point is the most important.  Re-writing the code as follows makes this clear:



    void F() 
    {
        var x = G();
        if(x != null)
        {
            // use x
        }
        else
        {
            // what now?
        }
    }
    

We can try to add the else clause, but how can the program possibly react in a meaningful way without knowing what it means for G to return null?  The point is that, while the defensive null check has prevented the application from crashing immediately, the inability to deal meaningfully with the null case means that most likely, the application is now in an inconsistent state (since F has not done whatever it was intended to do) and a crash would probably have been a more desirable outcome.  It would have been preferable to skip the null check altogether and allow a NullReferenceException to crash the program at the point of failure.  In summary, do not add null checks unless the meaning of null is known with respect to G.

Aside: The .NET framework is supposed to be designed in such a way that methods will not return null unless they explicitly document that they do so (citation?).  I suggest we follow the same practice in our code.

Example 4:



    class MyToolExtensionPoint: ExtensionPoint<ITool>
    {
    }
    
    void F()
    {
        MyToolExtensionPoint xp =
            new MyToolExtensionPoint();
        object[] extensions = xp.CreateExtensions();
        foreach (object obj in extensions)
        {
            ITool tool= obj as ITool;
            if (tool!= null)
            {
                // do something with tool
            }
        }
    }
    

C# introduced the "as" operator as means of performing a conditional cast.  While the operator does have legitimate uses, it seems to have gained widespread adoption in scenarios where a traditional cast would have been preferable.  Again, the relevant question is, referring to the example, is: what does it mean if obj is not an instance of ITool?  Is this a legitimate condition, or does it represent a programming defect?  If there were a legitimate possibility that obj was not an ITool, then this code might be sensible.  But pre-existing knowledge of the extension point framework tells us that obj by definition must be an instance of ITool, because it is an extension of the MyToolExtensionPoint.

So what's the harm in using "as"?  Similar to Example 3 (note the absence of an "else" clause), this use of "as" serves only to mask a potential defect, whereas a traditional cast would result in a ClassCastException at the point of failure, alerting developers to the problem.



## Communicating Exceptions to the User

 * since exceptions cannot be directly thrown to users, they must be translated into a UI event (eg message box)
 * in a layered application, note that it is important to do this at the highest possible level -- this is true even when all layers run in the same process
 * in the ClearCanvas Desktop framework, the ApplicationComponent/Tool layer is the preferred place to convert exceptions to UI events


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

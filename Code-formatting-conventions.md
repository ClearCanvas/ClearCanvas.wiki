1. Braces for code-blocks should always be on a line by themselves
````
    for (int i=0; i<100; ++i) 
    {
        // do something 
        // do more of something 
        // do yet more
    }
````

2. Single-line statements in some cases may have both braces on the same line.
````
   public int SomeProperty
   {
       get { return _propertyValue; }
       set { _propertyValue = value; }
   }
````

3. Tabs should use the tab character rather than spaces. This allows team
members who have different preferences for the amount of white  space to be
displayed onscreen to be configurable in the editor, that is, you don't want to
force someone to only ever see 4 space indents.

4. Case statements should be indented from the switch statement that encloses it.
````
    switch (level)
    {
        case QRLevel.Patient:
            throw new System.ArgumentOutOfRangeException("level", MySR.ExceptionDicomPatientLevelQueryInvalid);
               
        case QRLevel.Study:
            // set the Query Retrieve Level
                 
        default:
            // default behaviour
    }
````

5. Use document-generation style commenting throughout all publicly accessible entities in your design.
````
    /// <summary>
    /// Initializes a dataset with the required tags to ensure the C-FIND will work.
    /// </summary>
    /// <param name="cFindDataset">Dataset to be filled with certain required tags</param>
    /// <param name="level">Query/Retrieve level</param>
````

6. For internal documentation, use the double forward-slash whenever possible (to be prefered over the /* */ style).

7. There should be one space after a comma in a list of arguments passed to a method.
````
    AssembleCar(seventeenInchRims, v6Engine);
````

8. There should be a space surrounding operators.
````
    if (x == y)...
````

9. Do not use spaces inside brackets.
````
    selectedCar = TemplateCars[selectionIndex];
````
10. Put ```` using ```` references to namespaces outside of the namespace, as per Visual Studio's wizard-generated template code.
````
    using System;
    using System.IO;

    namespace ClearCanvas.NewTechnology
    {
       ...
    }
````

11. A suggested class structure is below. Use of appropriate #region sections will be left to the discretion of the developer.  For small classes, #region sections may clutter the file unnecessarily, but for large classes, it can be very helpful.  Note that the real goal here is readability. (Thanks to Dan Blanchard for contributing this list)

 * Public Types/Constants/Enums...
 * Internal Types/Constants/Enums...
 * Protected Types/Constants/Enums...
 * Private Types/Constants/Enums...
 * Public Events/Delegates...
 * Private Static Variables...
 * Internal Variables...
 * Protected Variables...
 * Private Variables...
 * Constructors...
 * Destructors / IDispose Implementation...
 * Public Static Properties...
 * Internal Static Properties...
 * Private Static Properties...
 * Public Properties...
 * Internal Properties...
 * Protected Properties...
 * Private Properties...
 * Public Static Methods...
 * Internal Static Methods...
 * Private Static Methods...
 * Public Methods...
 * Internal Methods...
 * Protected Methods...
 * Private Methods...
 * Private Event Handlers...
 * Public Abstracts/Virtual Methods...
 * Protected Overridden Methods...

1. Braces for code-blocks should always be on a line by themselves
````
    for(var i = 0; i < 100; i++) 
    {
        // do something 
    }
````

2. Single-line statements in some cases may have both braces on the same line.
````
   public int SomeProperty
   {
       get { return _someProperty; }
       set { _someProperty = value; }
   }
````

3. Tabs should use the tab character rather than spaces. This allows coders
with different preferences for the amount of white space to be
displayed onscreen to be configurable in the editor.

4. Case statements should be indented from the switch statement that encloses it.
````
    switch (level)
    {
        case QRLevel.Patient:
            throw new System.ArgumentOutOfRangeException("level", SR.ExceptionDicomPatientLevelQueryInvalid);
               
        case QRLevel.Study:
            // set the Query Retrieve Level
            break;
                 
        default:
            // default behaviour
    }
````

5. Use document-generation style commenting throughout all publicly accessible entities in your design.
````
    /// <summary>
    /// Initializes a dataset with the required tags to ensure the C-FIND will work.
    /// </summary>
    /// <param name="dataset">Dataset to be filled with certain required tags</param>
    /// <param name="level">Query/Retrieve level</param>
````

6. For internal documentation, use the double forward-slash whenever possible (rather than the /* */ style).

7. There should be one space after a comma in a list of arguments passed to a method.
````
    AssembleCar(seventeenInchRims, v6Engine);
````

8. There should be a space surrounding operators.
````
    if(x == y)...
````

9. Do not use spaces inside brackets.
````
    selectedCar = TemplateCars[selectionIndex];  // correct
    DriveCar(selectedCar);                       // correct
    DriveCar( selectedCar );                     // incorrect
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

1. When accessing a property within its own class, you may wish to use the "this" prefix for added clarity, e.g.:
````
    class MyClass
    {
      ...
      ...
        public int MyMethod()
        {
            return this.MyField * 2;
        }
    }
````

11. For large classes, use #region declarations to group related code to improve readability. The actual breakdown of #region sections is left to the discretion of the developer.
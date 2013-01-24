<!-- Name: DocumentationConventions -->
<!-- Version: 3 -->
<!-- Last-Modified: 2007/10/09 02:12:15 -->
<!-- Author: norman -->
# API Documentation Conventions

## Summary
*XML*: ```<summary></summary>```

*Applicable to*: Class, Interface, Property, Method, Event

*Required*: Mandatory

*Guideline*: This should be a terse, one line description.  Remember that for properties, methods and events, this is what appears in the "description" column in the class member listing, so it cannot be too long.

### Summary templates

#### Constructor summary
 
 * Default constructor: "Initializes a new instance of <class name>."
 * Overloaded constructors: "Initializes a new instance of <class name> with/from the specified <parameter name>."
 * *Example*: "Initializes a new instance of ImageViewerComponent with a specified layout manager."

#### Property summary

 * "Gets ..."
 * "Gets or sets ..."
 * *Example*: "Gets the number of columns of tiles in this ImageBox."

#### Boolean property summary

 * "Gets a value indicating whether ..."
 * "Gets or sets a value indicating whether ..."
 * *Example*: "Gets or sets a value indicating whether the PresentationImage is selected."

#### Event accessor summary

 * "Occurs when ..."
 * *Example*: "Occurs when the ImageViewerComponent is about to close."

#### EventArgs subclass summary

 * "Provides data for the [EventName] event."
 * *Example*: "Provides data for the DisplaySetSelected event."

#### ExtensionPoint summary

 * "Defines an extension point for/that...."
 * *Example*: "Defines an extension point for layout management"

#### Interface summary

 * "Defines..." (where interface acts as a primary object definition)
 * "Provides..." (where interface acts as a mixin)
 * *Example*: "Provides drawing functionality."

#### Exception summary

 * "The exception that is thrown when..." 
 * *Example*: "The exception that is thrown when DICOM image validation fails."

## Remarks

*XML*: ```<remarks></remarks>```

*Applicable to*: Class, Interface, Property, Method, Event

*Required*: Optional

*Guideline*: If the summary doesn't give sufficient description, then provide remarks.  Also, provide remarks when there are things that the plugin developer should be aware of when using the construct.  If remarks are long, use the <para> tag to break it up into paragraphs.

## Value

*XML*: ```<value></value>```

*Applicable to*: Property

*Required*: Optional

*Guideline*: If the range of allowable values is different from that implied by the type of the property, then include this.  Also, if the value can be null, describe the circumstances under which that can happen.

*Example*: "The currently selected IPresentationImage, or *null* if no IPresentationImage is currently selected."

## Param

*XML*: ```<param></param>```

*Applicable to*: Method

*Required*: Optional

*Guideline*: If it's not clear from the name and type of the parameter what the parameter is, then provide a description.

*Example*: "The Study Instance UID of the study to be loaded."

## Returns

*XML*: ```<returns></returns>```

*Applicable to*: Method

*Required*: Optional

*Guideline*: If it's not clear from the name and type of the return value what the return value is, then provide a description.

## Exception

*XML*: ```<exception></exception>```

*Applicable to*: Method

*Required*: Mandatory, if method throws an exception

*Guideline*: Provide the condition under which the exception is thrown. 

*Example*: "The study could not be opened."

## Code

*XML*: ```<code></code>```

*Applicable to*: Class, Interface, Property, Method, Event

*Required*: Optional

*Guideline*: Provide sample code if it helps explain usage. 

## Other guidelines
 
 * At minimum, all assemblies who's API might be consumed by a plugin developer need to be documented.  Right now, this includes:
   * ClearCanvas.Common.dll
   * ClearCanvas.Desktop.dll
   * ClearCanvas.Dicom.dll
   * ClearCanvas.ImageViewer.dll
 * At minimum, anything public and protected should be documented.
 * If a construct is public, but intended for consumption by the Framework only, (i.e., not intended for use by a plugin developer), then in the remarks section, indicate, "For internal Framework use only."
 * Whenever referring to a type, method, etc., always include a link by using the <see cref=""> tag.
 * Terminate all sentences with a period, no matter how short the sentence.
 * *null*, *true*, *false* should always be bolded	

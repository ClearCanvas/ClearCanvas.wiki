Pascal Case ( **P** )
First letter of every word is capitalized. There are no spaces or underscores between words. For example, *PhotometricInterpretation*.

Camel Case ( **c** )
First letter of every word, except the first word, is capitalized. There are no spaces or underscores between words. For example, *regionOfInterest*.

Underscore
The legitimate use of underscores, is to prefix class fields. For example, *_isStored*.

This table adapted from Lance Hunt's *C# Coding Standards for .NET*.

<table>
<tr>
<th>Identifier</th><th>Public</th><th>Protected</th><th>Internal</th><th>Private</th><th>Notes</th>
</tr>
<tr>
<td>Project File</td><td>P</td><td>n/a</td><td>n/a</td><td>n/a</td><td>Match Assembly and Namespace</td>
</tr>
<tr>
<td> Source File </td> <td>P</td><td> n/a </td><td>n/a</td><td>n/a </td><td> Match contained class </td>
</tr>
<tr><td> Other Files </td><td> P </td><td> n/a </td><td> n/a</td><td> n/a </td><td> Apply where possible </td></tr>

<tr><td> Namespace                       </td><td> P  </td><td> n/a  </td><td> n/a </td><td> n/a  </td><td>                           </td>
<tr><td> Class or Struct                 </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>  Do not prefix with '''C'''     </td>
<tr><td> Interface                       </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>  Prefix with a capital '''I'''  </td>
<tr><td> Generic Class                   </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>  Use '''T''' prefix for type    </td>
<tr><td> Method                          </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>  Use Verb or Verb-Object pair   </td>
<tr><td> Property                        </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>  Do not use '''Get''' or '''Set'</td>
<tr><td> Field                           </td><td> P  </td><td> x  </td><td> x </td><td> _c </td><td>  Classes should only use private fields. Structs can have public fields.</td>
<tr><td> Constant                        </td><td> P  </td><td> P  </td><td> P </td><td> _c </td><td>                                 </td>
<tr><td> Static Field                    </td><td> n/a  </td><td> n/a  </td><td> n/a </td><td> _c </td><td>  Only use private fields  </td>
<tr><td> Enum                            </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>  Values are also Pascal Case   </td>
<tr><td> Delegate                        </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>                                 </td>
<tr><td> Event                           </td><td> P  </td><td> P  </td><td> P </td><td> P  </td><td>                                 </td>
<tr><td> Local Variable                 </td><td> n/a  </td><td> n/a  </td><td> n/a </td><td> c  </td><td>                                 </td>
<tr><td> Parameter                       </td><td> n/a  </td><td> n/a  </td><td> n/a </td><td> c  </td><td>                                 </td>
</table>

 1. Abbreviations should not be used.
   * Examples of abbreviations: "comp" for "compute" or "computer", "num" for "number" or "win" for "window".
 1. Acronyms should only be used if their meaning is generally understood. A good guide to whether they are generally understood, is to run "define:acronym" in Google, and see if the correct meaning is among the first citations to come up. When in doubt, consult the rest of the team and get consensus.
   * Examples of acceptable abbreviations: "radar", "Dicom", "Adt", "Ris".
 1. Two-letter acronyms should have both letters use the same case.
   * Example: "System.IO", "Dashboard.UI", "ioStream", "uiButton".
   * Exception: ID, as in identity, is a word, not an abbreviation, and thus should not follow this rule; it should always be represented as either, "id" or, "Id".
 1. Acronyms of 3 letters or more in length should use Pascal or camel case as appropriate.
   * Examples: "Dicom", "Adt", "ris", "Xml"
 1. Methods or properties that return a Boolean value should be named so that they make a positive assertion.
   * Examples: "IsReady", "ContainsChildren", "BatchJobCompleted"
 1. Counting properties should have a Count suffix, rather than using "Num", or "NumberOf", etc. For example, use "ExamCount" rather than "NumberOfExams".

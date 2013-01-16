Pascal Case ( **P** )
First letter of every word is capitalized. There are no spaces or underscores between words. For example, *PhotometricInterpretation*.

Camel Case ( **c** )
First letter of every word, except the first word, is capitalized. There are no spaces or underscores between words. For example, *regionOfInterest*.

Underscore
The legitimate use of underscores, is to prefix class fields. For example, *_isStored*.

This table adapted from Lance Hunt's *C# Coding Standards for .NET*.

|| '''Identifier''' || '''Public''' || '''Protected''' || '''Internal''' || '''Private''' || '''Notes''' ||
|| Project File || '''P''' || x || x || x || Match Assembly and Namespace ||
|| Source File || '''P''' || x || x || x || Match contained class ||
|| Other Files || '''P''' || x || x || x || Apply where possible ||
|| Namespace || '''P''' || x || x || x || ||
|| Class or Struct || '''P''' || '''P''' || '''P''' || '''P''' || ||
|| Interface || '''P''' || '''P''' || '''P''' || '''P''' || Prefix with a capital '''I''' ||
|| Generic Class || '''P''' || '''P''' || '''P''' || '''P''' || Use '''T''' prefix for type identifier ||
|| Method || '''P''' || '''P''' || '''P''' || '''P''' || Use Verb or Verb-Object pair ||
|| Property || '''P''' || '''P''' || '''P''' || '''P''' || Do not use '''Get''' or '''Set''' prefix ||
|| Field || x || x || x || '''_c''' || Only use private fields ||
|| Constant || '''P''' || '''P''' || '''P''' || '''_c''' || ||
|| Static Field || x || x || x || '''_c''' || Only use private fields ||
|| Enum || '''P''' || '''P''' || '''P''' || '''P''' || Options are also Pascal Case ||
|| Delegate || '''P''' || '''P''' || '''P''' || '''P''' || ||
|| Event || '''P''' || '''P''' || '''P''' || '''P''' || ||
|| Inline Variable || x || x || x || '''c''' || ||
|| Parameter || x || x || x || '''c''' || ||

 1. Abbreviations should not be used.
   i. Examples of abbreviations: "comp" for "compute" or "computer", "num" for "number" or "win" for "window".
 1. Acronyms should only be used if their meaning is generally understood. A good guide to whether they are generally understood, is to run "define:acronym" in Google, and see if the correct meaning is among the first citations to come up. When in doubt, consult the rest of the team and get consensus.
   i. Examples of acceptable abbreviations: "radar", "Dicom", "Adt", "Ris".
 1. Two-letter acronyms should have both letters use the same case.
   i. Example: "System.IO", "Dashboard.UI", "ioStream", "uiButton".
   i. Exception: ID, as in identity, is a word, not an abbreviation, and thus should not follow this rule; it should always be represented as either, "id" or, "Id".
 1. Acronyms of 3 letters or more in length should use Pascal or camel case as appropriate.
   i. Examples: "Dicom", "Adt", "ris", "Xml"
 1. Methods or properties that return a Boolean value should be named so that they make a positive assertion.
   i. Examples: "!IsReady", "!ContainsChildren", "!BatchJobCompleted"

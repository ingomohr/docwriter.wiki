DocWriter 4.0 contains a number of changes that also affect the API provided. This page aims to help you migrate your code to DocWriter 4.0.

#### What Changed in 4.0? 👀 
* DocWriter now requires Java 17 to run
* Uses Docx4J 11.3.2 and Flexmark 0.64.0
* SimpleDocxProcessor's method ``replaceText`` has been renamed to ``replaceVariable``.
  * Also, variables (aka placeholders) now have format ``${var-name}`` instead of ``$(var-name)``.
    * ⚠️ This means you need to update your templates so that their variables fit the new format.
* ``TextReplacer``and ``TextReplacementRule`` have been removed.
  * Pls use ``SimpleDocxProcessor.replaceVariable()`` instead (or Docx4J's API directly)
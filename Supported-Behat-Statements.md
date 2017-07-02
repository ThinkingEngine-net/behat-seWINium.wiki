# Supported Behat Statements
The following reference can be used to define Regular Expressions - https://www.autoitscript.com/autoit3/docs/functions/StringRegExp.htm

## Given I am using seWINium
Used to assert you are using seWINium.

## Given I have a seWINium key
Use to assert a seWINium API key has been configured.

## Given I can contact seWINium
Used to Assert the seWINium driver is running and can be contacted using the port and API key.

## Given I can find a window titled "[Window Title]"
Identifies a desktop window desktop window with the exact [Window Title]

## Then I can select a window titled "[Window Title]"
Selects a desktop window desktop window with the exact [Window Title].  The selected window is used for all statements using the the keyword "selected window".

## Given I can find a window titled like "[Window Title Reg Exp]"
Identifies a desktop window desktop window that matches the regular expression [Window Title Reg Exp]

## Then I can select a window titled like "[Window Title Reg Exp]"
Selects a desktop window desktop window that matches the regular expression [Window Title Reg Exp].  The selected window is used for all statements using the the keyword "selected window".

## Given I can find a window with the class "[ClassName]"
Identifies a desktop window desktop window with the exact [ClassName].  The class name can be found be using the AutoIt tool [Au3Info](https://www.autoitscript.com/autoit3/docs/intro/au3spy.htm).

## Then I can select a window with the class "[ClassName]"
Selects a desktop window desktop window with the exact [ClassName].  The selected window is used for all statements using the the keyword "selected window". The class name can be found be using the AutoIt tool [Au3Info](https://www.autoitscript.com/autoit3/docs/intro/au3spy.htm).

## Given I can find a window with a class like "[ClassName Reg Exp]"
Identifies a desktop window desktop window that matches the regular expression [ClassName Reg Exp]. The class name can be found be using the AutoIt tool [Au3Info](https://www.autoitscript.com/autoit3/docs/intro/au3spy.htm).

## Then I can select a window with a class like "[ClassName Reg Exp]"
Selects a desktop window desktop window that matches the regular expression [ClassName Reg Exp].  The selected window is used for all statements using the the keyword "selected window". The class name can be found be using the AutoIt tool [Au3Info](https://www.autoitscript.com/autoit3/docs/intro/au3spy.htm).

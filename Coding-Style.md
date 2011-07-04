This document describes the recommended coding style for Razor-qt project. Nobody is forced to use this style, but to have consistent formatting of the source code files it is recommended to make use of it.

## Indentation
* No tabs
* 4 Spaces instead of one tab

## Variable declaration
* Each variable declaration on a new line
* Each new word in a variable name starts with a capital letter (so-called camelCase)
* Underlining is used only for special cases
* All class members must be prefixed with 'm'
* Avoid abbreviations
* Take useful names. No short names, except:
 * Single character variable names can denote counters and temporary variables whose purpose is obvious
 * Variables and functions start with a lowercase letter

_Example:_
```c++
// wrong
KProgressBar *prbar;
QString prtxt, errstr, file_Name;
class A 
{
private:
    int count;
}

// correct
KProgressBar *downloadProgressBar;
QString progressText;
QString errorString;
DbusMounter busMounter_hal;
DbusMounter busMounter_udisk;
class A 
{
private:
    int mCount;
}
```
## Whitespace
* Use blank lines to group statements
* Use one space after each keyword
* For pointers or references, use a single space before '*' or '&', but not after
* No space after a cast

_Example:_
```c++
// wrong
QString* myString;
if(true)
{
}
 
// correct
QString *myString;
if (true) 
{
}
```
## Braces
???

## Switch statements
Case labels are on the same column as the switch

Example:
```c++
// correct
switch (myEnum) 
{
case Value1:
    doSomething();
    break;
case Value2:
    doSomethingElse();
    // fall through
default:
    defaultHandling();
    break;
}
```
## Line breaks
Try to keep lines shorter than 100 characters, inserting line breaks as necessary.

## Including headers
* If you add #includes for Qt classes, use both the module and class name. This allows library code to be used by applications without excessive compiler include paths.
Example:
```c++
// wrong
#include <QString>

// right
#include <QtCore/QString>
```

* In source files, include specialized headers first, then generic headers.
Example:
```c++
// right
#include <qstring.h> // Qt class
#include <new> // STL stuff
#include <limits.h> // system stuff
```
* If you need to include qplatformdefs.h, always include it as the first header file.
* If you need to include qt_x11_p.h, always include it as the last header file.


## Other helpful documents
* http://developer.qt.nokia.com/wiki/Coding_Conventions
* http://doc.qt.nokia.com/qq/qq13-apis.html
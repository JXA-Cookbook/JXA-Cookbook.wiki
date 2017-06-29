# Using Objective C (ObjC) with JXA
![Under Construction](https://dl.dropboxusercontent.com/u/7107976/Images/Under-Construction-Bulldozer.gif)<br>
![Updated](https://user-images.githubusercontent.com/11052885/27666742-9eb026c8-5c3b-11e7-9201-ee256f70c4fa.gif)  **2017-06-28  7:27 PM CT**

2017-06-24  10:38 PM CT -- As the sign says, this page is under construction, and this is the FIRST, very rough, draft.

#### Authors
While we are in draft mode, I'd ask that each person who contributes identify him/herself here just so all know who is working on this page.  I'd love to turn over leadership of this page to a person more knowledgeable than I in JXA ObjC.
* [JMichaelTX](https://github.com/JMichaelTX), 2017-06-24, originating author. 

***

##### Table of Contents
1. [Purpose](##Purpose)
2. [What is ObjC, and Why Should I use It?](##What-is-ObjC, and Why Should I use It?)
3. [Basics of Declaring and Using ObjC with JXA](##Basics-of-Declaring-and-Using-ObjC-with-JXA)
4. [References](##References)
5. [AppleScript ObjC Examples](##AppleScript-ObjC-Examples)
6. [Examples by Category](##Examples-by-Category)
7. [Search Tools](##Search-Tools)
8. [Related Issues](##Related-Issues)

***

## Purpose

IMO, use of Objective-C, or "ObjC" as I'll refer to it, with JXA has very limited documentation, yet it is very powerful as we have seen with AppleScript Objective-C (ASObjC).  My proposed intent for this JXA page is to provide a major reference for this subject.  It  probably will be a combination of links to references, and some key examples.  If we get enough content, then maybe we will need some sub-pages.  If you see the intent of this page differently, then please speak (write) out, and let us all know your thoughts.

I don't even have a good outline yet, so I'll just list the section titles that I see we need, without regard to order at this point.  At some point we will likely need to reorder the sections.

Please contribute!  I am _not_ an expert nor experienced user with ObjC, let alone with ObjC and JXA.  So, while I'll share what little I know, and what references I have, _please_ contribute what you have.

So, I am going to list the outline as h2 paragraphs, and we can fill in the blanks as we go, and reorder at any time.

## What is ObjC, and Why Should I use It?
JXA has a built-in Objective-C bridge that enables you to access the file system and Cocoa frameworks, such as Foundation and AppKit.  This access is more powerful, and often much faster, that the traditional scripting-bridge that has long been used by AppleScript.  In many, if not most, cases where you might normally use a reference to the Finder, System Events, or a Shell Script, JXA ObjC can provide a much faster results.  Sometimes JXA ObjC will allow you to do things not otherwise possible.

Using ObjC with JXA enables you design user interfaces for scripts that have the same look and feel of any other Cocoa app.


## Basics of Declaring and Using ObjC with JXA
The primary access points for the Objective-C bridge are the global properties ObjC and $.

## References
### Apple
1. [JXA Objective-C Bridge](https://developer.apple.com/library/content/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/Articles/OSX10-10.html#//apple_ref/doc/uid/TP40014508-CH109-SW17), Apple macOS 10.10 Release Notes, Updated: 2015-09-16.

### Other

## AppleScript ObjC Examples
Hopefully we can convert each of these into JXA ObjC scripts.
Please post links to all useful ASObjC scripts that you know of.

## Examples by Category
### Files and Folders
### Web Page Tools
#### 1. Getting HTML Source from a URL without a Web Browser
This is very powerful, and much faster as I have found.  Just set the URL of the web page, and get the HTML source code without ever opening any web browser.

**JXA ObjC Script**
```javascript
var urlStr = "https://stackoverflow.com/";
var htmlStr = getHTMLSource(urlStr);
htmlStr.substring(0,200);


//~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
function getHTMLSource(pURL) {    //  @HTML @Web @URL @OBjC
/*      Ver 1.0    2017-06-24
---------------------------------------------------------------------------------
  PURPOSE:  Get the HTML Source Code for the specified URL.
  PARAMETERS:
    • pURL    | string  |  URL of Page to get HTML of
  RETURNS:    | string  |  html source of web page
  REF:  
    1.  AppleScript Handler by @ccstone
        on getUrlSource:urlStr
—————————————————————————————————————————————————————————————————————————————————
*/

//  framework "Foundation" is built-in to JXA, and is referenced by the "$"

var nsURL     = $.NSURL.URLWithString(pURL);
var nsHTML     = $.NSData.dataWithContentsOfURL(nsURL);
var nsHTMLStr = $.NSString.alloc.initWithDataEncoding(nsHTML, $.NSUTF8StringEncoding);

var htmlStr   = ObjC.unwrap(nsHTMLStr);

return htmlStr;
  
} //~~~~~~~~~~~~~~~ END OF function getHTMLSource ~~~~~~~~~~~~~~~~~~~~~~~~~

```
**RESULTS**
```javascript
"<!DOCTYPE html>\r\n<html>\r\n\r\n<head>\r\n\r\n<title>Stack Overflow</title>\r\n    <link rel=\"shortcut icon\" href=\"https://cdn.sstatic.net/Sites/stackoverflow/img/favicon.ico?v=4f32ecc8f43d\">\r\n    <link rel=\"app"
```

**Corresponding AppleScript ObjC**
```applescript
  use framework "Foundation"
  use scripting additions

  set urlStr to "https://stackoverflow.com/"
  set htmlStr to my getUrlSource:urlStr

on getUrlSource:urlStr
  set theURL to current application's class "NSURL"'s URLWithString:urlStr
  set theData to current application's NSData's dataWithContentsOfURL:theURL
  set theString to current application's NSString's alloc()'s initWithData:theData encoding:(current application's NSUTF8StringEncoding)
  set theString to theString as text
  return theString
end getUrlSource:
```

## Search Tools
 
## Related Issues

1. [How to work with ObjC functions with pointer parameters?](https://github.com/JXA-Cookbook/JXA-Cookbook/issues/27)
2. [NSMatrix selectCell](https://github.com/JXA-Cookbook/JXA-Cookbook/issues/26)
3. [read file as class utf8](https://github.com/JXA-Cookbook/JXA-Cookbook/issues/25)
4. [Reading/setting input language ? (Requires reading CFStringRef or casting to NSString)](https://github.com/JXA-Cookbook/JXA-Cookbook/issues/13)
5. [getClipboardTypes()](https://github.com/JXA-Cookbook/JXA-Cookbook/issues/12#issuecomment-162241060)
***

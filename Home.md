JavaScript for Automation Cookbook
==================================


Setting Up
----------

### The Easiest Way

Why don't you open the Script Editor?


### Advanced: Starting the REPL

```javascript
osascript -il JavaScript
```

- `-i` means interactive mode
- `-l JavaScript` specifies the language. Otherwise, it is AppleScript. You probably don't want to use it :stuck_out_tongue:.


### Advanced: Creating a Shebang Script

```javascript
#!/usr/bin/env osascript -l JavaScript

function run(argv) {
  console.log(JSON.stringify(argv))
}
```


Getting the Application Instance
--------------------------------

You should get an application instance and add scripting additions to it. This allows you to use [standard AppleScript commands](https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html), such as displaying various kind of dialogs. For more information, read [the official release note](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html#//apple_ref/doc/uid/TP40014508-CH109-SW13).

```javascript
var app = Application.currentApplication()
app.includeStandardAdditions = true
```


User Interactions
-----------------

[display alert]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW11
[display dialog]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW12

You know, `alert`, `prompt` and `confirm` is missing. We can reimplement it in JavaScript for Automation!

### alert

__AppleScript Equivalent:__ [display alert]() "wow"

```javascript
app.displayAlert('wow')
// => {"buttonReturned":"OK"}
```


__AppleScript Equivalent:__ [display alert]() "wow" message "I like JavaScript"

```javascript
app.displayAlert('wow', { message: 'I like JavaScript' })
// => {"buttonReturned":"OK"}
```

#### Shim

```
function alert(text, informationalText) {
  var options = { }
  if (informationalText) options.message = informationalText
  app.displayAlert(text, options)
}
```


### prompt

__AppleScript Equivalent:__ [display dialog]() "What is your name?" default answer ""

```javascript
app.displayDialog('What is your name?', { defaultAnswer: "" })
// => {"buttonReturned":"OK", "textReturned":"Text you entered"}
// OR !! Error on line 1: Error: User canceled.
```

#### Shim

```javascript
function prompt(text, defaultAnswer) {
  var options = { defaultAnswer: defaultAnswer || '' }
  try {
    return app.displayDialog('What is your name?', options).textReturned
  } catch (e) {
    return null
  }
}
```


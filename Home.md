JavaScript for Automation Cookbook
==================================


Conventions Used in This Cookbook
---------------------------------

To ensure consistency throughout this cookbook, this cookbook follows [npm's coding style](https://www.npmjs.org/doc/coding-style.html), with these differences:

- Commas come last instead of first
- Use one variable per `var` declaration.
- No space before declaring an anonymous function (e.g. `function() {`).


Tables of Contents
------------------

* [[Setting Up]]
* [[User Interactions]]
* [[Important: Getting the Application Instance|Getting the Application Instance]]
* [[User Interactions]]
* [[User Interaction with Files and Folders]]
* [[Shell Scripting]]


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

All examples assume that you already have an `app` variable referring to the current application with scripting additions added.


User Interactions
-----------------

[display alert]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW11
[display dialog]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW12

You know, `alert`, `prompt` and `confirm` is missing. We can reimplement it in JavaScript for Automation!

### alert

__AppleScript Equivalent:__ [display alert]() "wow"

```javascript
app.displayAlert('wow')
//    => {"buttonReturned":"OK"}
```


__AppleScript Equivalent:__ [display alert]() "wow" message "I like JavaScript"

```javascript
app.displayAlert('wow', { message: 'I like JavaScript' })
//    => {"buttonReturned":"OK"}
```

__Shim:__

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
//    => {"buttonReturned":"OK", "textReturned":"Text you entered"}
// OR !! Error on line 1: Error: User canceled.
```

__Shim:__

```javascript
function prompt(text, defaultAnswer) {
  var options = { defaultAnswer: defaultAnswer || '' }
  try {
    return app.displayDialog(text, options).textReturned
  } catch (e) {
    return null
  }
}
```


### confirm

__AppleScript Equivalent:__ [display dialog]() "How old are you?"

```javascript
app.displayDialog('How old are you?')
//    => {"buttonReturned":"OK"}
// OR !! Error on line 1: Error: User canceled.
```

__Shim:__

```javascript
function confirm(text, defaultAnswer) {
  try {
    app.displayDialog(text)
    return true
  } catch (e) {
    return false
  }
}
```

### Choose from list

[choose from list]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW7

__AppleScript Equivalent:__ [choose from list][] { "red", "green", "blue" }

```javascript
app.chooseFromList(['red', 'green', 'blue'])
//    => ["blue"]
// OR => false
```

#### With Prompt

__AppleScript Equivalent:__ [choose from list][] { "red", "green", "blue" } with prompt "What is your favorite color?"

```javascript
app.chooseFromList(['red', 'green', 'blue'], { withPrompt: 'What is your favorite color?' })
```


#### Multiple Selections

__AppleScript Equivalent:__ [choose from list][] { "red", "green", "blue" } with prompt "What is your favorite color?" with multiple selections allowed

```javascript
app.chooseFromList(['red', 'green', 'blue'],
  { withPrompt: 'What is your favorite color?',
    multipleSelectionsAllowed: true })
```

### Displaying Notifications

```javascript
app.displayNotification('The file has been converted',
  { withTitle: 'Success', subtitle: 'Done' })
```




User Interaction with Files and Folders
---------------------------------------

### Open File Dialog

[choose file]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW4

Using the [choose file][] command.

```javascript
app.chooseFile()
app.chooseFile({ withPrompt: 'Please select the first image' })
//    => Path("/Users/dtinth/npm-debug.log")
// OR !! Error on line 1: Error: User canceled.
```

#### File Types

```javascript
app.chooseFile({ withPrompt: 'Select the first image', ofType: ['public.jpeg', 'public.png'] })
```

__Note:__ Refer to [UTI Reference](https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/UTIRef/Articles/System-DeclaredUniformTypeIdentifiers.html#//apple_ref/doc/uid/TP40009259-SW1) for list of file types.


### Save File Dialog

[choose file name]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW5

Use [choose file name][] command.

```javascript
>> app.chooseFileName()
//    => Path("/Users/dtinth/untitled")
```


### Choose Folder

[choose folder]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW6

Use the [choose folder][] command.

```javascript
>> app.chooseFolder()
//    => Path("/Users/dtinth/Screenshots")
```

__Note:__ To convert Path object into string, [call the `.toString()` method on it](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html).


Shell Scripting
---------------

```javascript
app.doShellScript('ls')
//    => "README.md\rbutton.svg"

app.doShellScript('false')
//    !! Error on line 1: Error: The command exited with a non-zero status.
```


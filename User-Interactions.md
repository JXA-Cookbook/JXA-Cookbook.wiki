<div align=right><kbd><strong>
    <a href="Getting-the-Application-Instance">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="User-Interaction-with-Files-and-Folders">next →</a>
</strong></kbd></div><br>

[display alert]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW11
[display dialog]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW12
[choose from list]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW7
[display notification]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW224

You know, `alert`, `prompt` and `confirm` is missing. We can reimplement it in JavaScript for Automation!

__Note:__ The `alert`, `prompt`, and `confirm` shims are available on [npm](https://www.npmjs.org/package/jxapp). To use it, see [this recipe](https://github.com/JXA-Cookbook/JXA-Cookbook/wiki/Importing-Scripts#lets-do-it).

__Note:__ iTunes cannot display system alert dialogues by default (neither can any app). Use `app.includeStandardAdditions = true`. Credits: [Alex Guyot](http://www.macstories.net/tutorials/getting-started-with-javascript-for-automation-on-yosemite/)

alert
-----

__AppleScript Equivalent:__ [display alert][] "wow"

```javascript
app.displayAlert('wow')
//    => {"buttonReturned":"OK"}
```


__AppleScript Equivalent:__ [display alert][] "wow" message "I like JavaScript"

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


prompt
------

__AppleScript Equivalent:__ [display dialog][] "What is your name?" default answer ""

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

__Cancelling__

If a user clicks the dialog **Cancel** button, JXA throws an `Error()` with a custom `errorNumber` property of `-128`. The runtime has special handling for this error; unless caught, an error with code -128 will silently abort the script/workflow (no error dialog shown). This is useful in an Automator workflow where **Run Javascript** is followed by subsequent actions. The following can be used to emulate the dialog's User Canceled action:

```
var e = new Error("User canceled.") // message can be changed to anything
e.errorNumber = -128 // required - macOS error code for "User cancelled."
throw e
```

confirm
-------

__AppleScript Equivalent:__ [display dialog][] "Delete resource forever?"

```javascript
app.displayDialog('Delete resource forever?')
//    => {"buttonReturned":"OK"}
// OR !! Error on line 1: Error: User canceled.
```

__Shim:__

```javascript
function confirm(text) {
  try {
    app.displayDialog(text)
    return true
  } catch (e) {
    return false
  }
}
```


Choose from list
----------------

__AppleScript Equivalent:__ [choose from list][] { "red", "green", "blue" }

```javascript
app.chooseFromList(['red', 'green', 'blue'])
//    => ["blue"]
// OR => false
```

### With Prompt

__AppleScript Equivalent:__ [choose from list][] { "red", "green", "blue" } with prompt "What is your favorite color?"

```javascript
app.chooseFromList(['red', 'green', 'blue'], { withPrompt: 'What is your favorite color?' })
```


### Multiple Selections

__AppleScript Equivalent:__ [choose from list][] { "red", "green", "blue" } with prompt "What is your favorite color?" with multiple selections allowed

```javascript
app.chooseFromList(['red', 'green', 'blue'],
  { withPrompt: 'What is your favorite color?',
    multipleSelectionsAllowed: true })
```

Displaying Notifications
------------------------

Use the [display notification][] command.

```javascript
app.displayNotification('The file has been converted',
  { withTitle: 'Success', subtitle: 'Done' })
```
__Note__: `displayNotification` will return a privilege error unless it is run on `Application.currentApplication()` (and `.includeStandardAdditions` is `true`)

Set volume
----------
__AppleScript Equivalent:__ `set volume output volume 10`

```javascript
app.includeStandardAdditions = true
app.setVolume(null, {outputVolume: 100})
```

<div align=right><kbd><strong>
    <a href="Getting-the-Application-Instance">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="User-Interaction-with-Files-and-Folders">next →</a>
</strong></kbd></div>
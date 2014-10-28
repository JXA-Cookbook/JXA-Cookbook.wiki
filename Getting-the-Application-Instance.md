
You should get an application instance and add scripting additions to it. This allows you to use [standard AppleScript commands](https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html), such as displaying various kind of dialogs. For more information, read [the official release note](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html#//apple_ref/doc/uid/TP40014508-CH109-SW13).

```javascript
var app = Application.currentApplication()
app.includeStandardAdditions = true
```

All examples assume that you already have an `app` variable referring to the current application with scripting additions added.
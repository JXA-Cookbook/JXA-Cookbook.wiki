<div align=right><kbd><strong>
    <a href="ES6-Features-in-JXA">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="User-Interactions">next →</a>
</strong></kbd></div><br>

You should get an application instance and add scripting additions to it. This allows you to use [standard AppleScript commands](https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html), such as displaying various kind of dialogs. For more information, read [the official release note](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html#//apple_ref/doc/uid/TP40014508-CH109-SW13).

```javascript
var app = Application.currentApplication()
app.includeStandardAdditions = true
```

All examples assume that you already have an `app` variable referring to the current application with scripting additions added.

Checking that an application is running before using `Application()`
--------------------------------------------------------------------

In some cases, `Application()` will wait forever (probably for the application to start) which effectively blocks your script and you may not want it to sit forever (you may even want to launch the application if it is not running). The most common case of this happening is when the application is not yet launched. And may leave you puzzled as there will be no output (especially if you are connecting via SSH).

Since OSX 10.11, this has been simplified by the addition of a boolean `.running()` property to the Application class:

```javascript
    // Evaluating .running() doesn't launch a non-running application
    if (Application('TaskPaper').running()) {
        
        // ...
    }
```

On systems running OSX 10.10, there are various (less direct) ways to do this. Most typical applications (that is, the ones that are in `/Applications`) have a unique bundle identifier. Certainly all the Apple ones do (to get an app's identifier view its `Info.plist` file with `plutil -p`). You can use the Objective-C bridge to verify an application is running before attempting to get its instance by string:

```javascript
// Look for iTunes
ObjC.import('stdlib')
ObjC.import('AppKit')
var isRunning = false
var apps = $.NSWorkspace.sharedWorkspace.runningApplications // Note these never take () unless they have arguments
apps = ObjC.unwrap(apps) // Unwrap the NSArray instance to a normal JS array
var app, itunes
for (var i = 0, j = apps.length; i < j; i++) {
  app = apps[i]

  // Another option for comparison is to unwrap app.bundleIdentifier
  // ObjC.unwrap(app.bundleIdentifier) === 'org.whatever.Name'

  // Some applications do not have a bundleIdentifier as an NSString
  if (typeof app.bundleIdentifier.isEqualToString === 'undefined') {
    continue;
  }

  if (app.bundleIdentifier.isEqualToString('com.apple.iTunes')) {
    isRunning = true;
    break;
  }
}

if (!isRunning) {
  $.exit(1)
}

itunes = Application('iTunes')
```

You can also `ps` (which works for all types of processes):

```javascript
ObjC.import('Foundation')

var pipe = $.NSPipe.pipe
var file = pipe.fileHandleForReading  // NSFileHandle
var task = $.NSTask.alloc.init

task.launchPath = '/bin/ps'
task.arguments = ['aux']
task.standardOutput = pipe  // if not specified, literally writes to file handles 1 and 2

task.launch // Run the command `ps aux`

var data = file.readDataToEndOfFile  // NSData
file.closeFile

// Call -[[NSString alloc] initWithData:encoding:]
data = $.NSString.alloc.initWithDataEncoding(data, $.NSUTF8StringEncoding)
var lines = ObjC.unwrap(data).split('\n') // Note we have to unwrap the NSString instance
var line
for (var i = 0, j = lines.length; i < j; i++) {
    line = lines[i]
    if (/iTunes$/.test(line)) {
        iTunesRunning = true
        break
    }
}
```

With `NSWorkspace` you can start the application too (yes this works over SSH):

```javascript
ObjC.import('AppKit')
$.NSWorkspace.sharedWorkspace.launchApplication('/Applications/iTunes.app')
```

Note that although [the documentation on `launchApplication`](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/ApplicationKit/Classes/NSWorkspace_Class/index.html#//apple_ref/occ/instm/NSWorkspace/launchApplication:) states that `.app` is not required for the path it appears to be necessary in this case.

Start the application hidden by bundle identifier (iTunes in this case):

```javascript
ObjC.import('AppKit')
$.NSWorkspace.sharedWorkspace.launchAppWithBundleIdentifierOptionsAdditionalEventParamDescriptorLaunchIdentifier(
  'com.apple.iTunes',
  $.NSWorkspaceLaunchAsync | $.NSWorkspaceLaunchAndHide,
  $.NSAppleEventDescriptor.nullDescriptor,
  null
)
```

<div align=right><kbd><strong>
    <a href="ES6-Features-in-JXA">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="User-Interactions">next →</a>
</strong></kbd></div>
[do shell script]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW40

Running Shell Scripts
---------------------

Use the [do shell script][] command. As far as I know, you can't directly get the `stderr` or `stdout` when the command returns non-zero status.

```javascript
app.doShellScript('ls')
//    => "README.md\rbutton.svg"

app.doShellScript('false')
//    !! Error on line 1: Error: The command exited with a non-zero status.
```


Setting Exit Code
-----------------

In shebang scripts, it is often useful to set exit code to signify success or failure.

[JXA allows you to import some standard C libraries as well](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html#//apple_ref/doc/uid/TP40014508-CH109-SW18). To set the exit status, we can call [exit(3)](http://linux.die.net/man/3/exit) from `stdlib.h`.

```javascript
ObjC.import('stdlib')
$.exit(123)
```

Checking that an application is running before using `Application()`
--------------------------------------------------------------------

In some cases, `Application()` will wait forever (probably for the application to start) which effectively blocks your script and you may not want it to sit forever (you may even want to launch the application if it is not running). The most common case of this happening is when the application is not yet launched. And may leave you puzzled as there will be no output (especially if you are connecting via SSH).

There are many ways to do this, but most typical applications (that is, the ones that are in `/Applications`) have a unique bundle identifier. Certainly all the Apple ones do (to get an app's identifier view its `Info.plist` file with `plutil -p`). You can use the Objective-C bridge to verify an application is running before attempting to get its instance by string:

```javascript
// Look for iTunes
ObjC.import('stdlib')
ObjC.import('AppKit')
var isRunning = false
var apps = $.NSWorkspace.sharedWorkspace.runningApplications // Note these never take () unless they have arguments
apps = ObjC.unwrap(apps) // Unwrap the NSArray instance to a normal JS array
var app, itunes
for (var i = 0, j = apps.len; i < j; i++) {
  app = apps[i]

  // Another option for comparison is to unwrap app.bundleIdentifier
  // Objc.unwrap(app.bundleIdentifier) === 'org.whatever.Name'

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
NSUTF8StringEncoding = 4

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
data = $.NSString.alloc.initWithDataEncoding(data, NSUTF8StringEncoding)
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
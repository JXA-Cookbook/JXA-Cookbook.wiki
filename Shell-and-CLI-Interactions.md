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

Or, just use C:

```javascript
#!/usr/bin/env osascript -l JavaScript

ObjC.import('stdlib')

function run(argv) {
  status = $.system(argv.join(" "))
  $.exit(status) // But we still don't ever exit non-zero?
}
```

Accessing the environment
-------------------------
To read a single variable, use the `getenv()` function from C, For example, to get the application running (sometimes equivalent to `argv[0]`):

```javascript
ObjC.import('stdlib')
$.getenv('_') // This should always be '/usr/bin/osascript'
```

To get all of the environment variables, use `NSProcessInfo` and unwrap the `environment` dictionary to an object, then unwrap each string:

```javascript
ObjC.import('Foundation')
var env = $.NSProcessInfo.processInfo.environment // -[[NSProcessInfo processInfo] environment]
env = ObjC.unwrap(env)
for (var k in env) {
    console.log('"' + k + '": ' + ObjC.unwrap(env[k]))
}
```

Arguments
---------
Use `NSProcessInfo` with the `arguments` array:

```javascript
ObjC.import('Foundation')

var args = $.NSProcessInfo.processInfo.arguments

// Build the normal argv/argc
var argv = []
var argc = args.count // -[NSArray count]

for (var i = 0; i < argc; i++) {
    argv.push( ObjC.unwrap( args.objectAtIndex(i) ) ) // -[NSArray objectAtIndex:]
}
delete args
```

Setting Exit Code
-----------------

In shebang scripts, it is often useful to set exit code to signify success or failure.

[JXA allows you to import some standard C libraries as well](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html#//apple_ref/doc/uid/TP40014508-CH109-SW18). To set the exit status, we can call [exit(3)](http://linux.die.net/man/3/exit) from `stdlib.h`.

```javascript
ObjC.import('stdlib')
$.exit(123)
```
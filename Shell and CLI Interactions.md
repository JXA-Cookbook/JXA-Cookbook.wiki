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
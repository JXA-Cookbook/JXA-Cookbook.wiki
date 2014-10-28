
[do shell script]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW40

Use the [do shell script][] command.

```javascript
app.doShellScript('ls')
//    => "README.md\rbutton.svg"

app.doShellScript('false')
//    !! Error on line 1: Error: The command exited with a non-zero status.
```
JavaScript for Automation Cookbook
==================================

Starting the REPL
-----------------

```javascript
osascript -il JavaScript
```

- `-i` means interactive mode
- `-l JavaScript` specifies the language. Otherwise, it is AppleScript. You probably don't want to use it :stuck_out_tongue:.


Creating a Shebang Script
-------------------------

```javascript
#!/usr/bin/env osascript -l JavaScript

function run(argv) {
  console.log(JSON.stringify(argv))
}
```

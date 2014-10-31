The Easiest Way
---------------

Why don't you open the Script Editor?


Running the REPL (read-eval-print-loop)
---------------------------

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


Creating a Mac OS X Service
---------------------------

Open __Automator.app__ and create a new "Service". Drag the "Run JavaScript" action, then add your code.

![](http://i.imgur.com/3HdAbIU.png)

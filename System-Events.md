The __System Events__ application lets you automate the GUI in any application. You can see some examples in [AppleScript Wikibook](http://en.wikibooks.org/wiki/AppleScript_Programming/System_Events).

```javascript
var se = Application('System Events')
```

Sending Keystrokes
------------------

```javascript
se.keystroke('Hello')
se.keystroke('a', { using: 'command down' })
```

Start the Screen Saver
----------------------

__AppleScript Equivalent:__ tell application "System Events" to start the current screen saver

However, the verb here is _start_, and the _current screen saver_ is the noun. So converting that to JavaScript-speak makes it look like this:

```javascript
se.start(se.currentScreenSaver)
```


Network: Connecting to a VPN or Other Network Service
-----------------------------------------------------

Assuming you have a VPN service called "MyVPN" in the network preferences. You can use JXA to tell your computer to connect to it.

__AppleScript Equivalent:__ tell application "System Events" to disconnect service "MyVPN" of network preferences

```javascript
se.connect(se.networkPreferences.services["MyVPN"])
```
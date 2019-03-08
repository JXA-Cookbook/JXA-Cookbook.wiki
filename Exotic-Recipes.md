Various strange hacks and cool stuff.


Suppressing osascript's Last Statement Result
---------------------------------------------

As mentioned in [Invoking JXA from Shell Scripts](https://github.com/dtinth/JXA-Cookbook/wiki/Using-JavaScript-for-Automation#invoking-jxa-from-shell-scripts) section, `osascript` will print the result of the last statement that is run. You can end your script with `void 0` to force last statement to have undefined value. However, a blank line will be printed instead.

Sometimes this is unwanted. You can just tell the `osascript` process to [`exit(3)`](http://linux.die.net/man/3/exit).

```javascript
ObjC.import("stdlib")
$.exit(0)
```


Using CoffeeScript
------------------

`osascript` supports reading scripts from standard input. That means you can compile CoffeeScript and pipe it into osascript.

### Example

Here is an example script that renames selected files in Finder — changes `@2x` to `_2x`.

rename.coffee:

```coffee
for file in Application('Finder').selection()
  file.name = file.name().replace '@2x', '_2x'
```

Running it:

```bash
coffee -cp rename.coffee | osascript -l JavaScript
```

Using TypeScript
----------------

Like CoffeeScript, using TypeScript is easily done by first compiling and then sending the output to `osascript -l JavaScript`.

[*jxa-lib*](https://github.com/Tatsh/jxa-lib) is available to provide type information. In an editor like VS Code, this makes figuring out which properties to use much simpler, including what arguments are passed. Not everything is included yet, but the most basic to many advanced use cases are possible.

jxa-lib also contains a library. In compiled form with browserify, a lot of cruft like calls to `ObjC.bindFunction` can be avoided. `malloc` can be correctly after using a standard import:

```javascript
import { malloc } from 'jxa-lib/lib/stdlib';`
```

An example of AppleScript to TypeScript:

```applescript
tell application "iTunes"
    if selection is {} then
        display dialog "No tracks selected. Select some tracks with some
                        stale tags."
            buttons {"I will!"}
            default button 1 with icon 0
    else
        set sel to selection
        repeat with myTrack in sel
            if myTrack's class is file track then
                tell myTrack
                    refresh myTrack
                end tell
            end if
        end repeat
        display dialog "Selected tags have been freshened up."
            buttons {"Okay"}
            default button 1
    end if
end tell
```

```typescript
const app = Application('iTunes') as ITunesApplication;
app.includeStandardAdditions = true;

if (!app.selection().length) {
    const msg = 'No tracks selected. Select some tracks with some stale tags.';
    app.displayDialog(msg, {
        buttons: ['I will!'],
        defaultButton: 1,
        withIcon: 0
    });
} else {
    for (const track of app.selection()) {
        if (track.class() === 'fileTrack') {
            app.refresh(track as FileTrack);
        }
    }

    app.displayDialog('Selected tags have been freshened up.', {
        buttons: ['Okay'],
        defaultButton: 1
    });
}
```

To build this, `tsconfig.json` must be made aware of *jxa-lib* like any other TypeScript project. Something like Browserify should be used to combine the code into one file.

---

<p>
    <a name="requiring-other-commonjs-and-nodejs-modules-using-browserify"></a>
    <a name="requiring-commonjs-and-npm-modules-using-browserify"></a>
    The sections about importing other scripts have been moved to [[Importing Scripts]].
</p>


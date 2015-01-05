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

---

<p>
    <a name="requiring-other-commonjs-and-nodejs-modules-using-browserify"></a>
    <a name="requiring-commonjs-and-npm-modules-using-browserify"></a>
    The sections about importing other scripts have been moved to [[Importing Scripts]].
</p>


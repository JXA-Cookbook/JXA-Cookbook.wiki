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


Requiring Other CommonJS and Node.js Modules Using Browserify
-------------------------------------------------------------

Thanks to [browserify](https://github.com/substack/node-browserify), you can bundle Node.js script to run on JXA environment as well. However, some things need to be taken care of:

- No `global` and `window` variable exist, but the global object can be accessed using `this`. Some node modules checks for `global` and `window` instead of `this`.
- The resulting "browserified" script returns a function, which will always be printed when execution finishes.

With that in mind, we can create a command to run a Node.js script like this:

```bash
(echo 'window = this;'; browserify file.js; echo ';ObjC.import("stdlib");$.exit(0)') | osascript -l JavaScript
```


### Example

This CoffeeScript code shows the name of the largest file that is selected in Finder. It depends on [`_.max`](https://lodash.com/docs#max) from [Lo-Dash](https://lodash.com/).

largest.coffee:

```coffee
{ max } = require 'lodash'

largest = max Application('Finder').selection(), (f) -> f.size()
console.log "Largest file is #{largest.name()}"
```

Make sure you installed the required libraries and tools:

```bash
npm install -g browserify
npm install coffeeify lodash
```

Now we can use [coffeeify](https://github.com/substack/coffeeify) to allow browserify to compile CoffeeScript, and pipe the result directly to `osascript`.

```bash
(echo 'window = this;'; browserify -t coffeeify largest.coffee; echo ';ObjC.import("stdlib");$.exit(0)') | osascript -l JavaScript
```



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

<a name="requiring-other-commonjs-and-nodejs-modules-using-browserify"></a>

Requiring CommonJS and npm Modules Using Browserify
---------------------------------------------------

Imagine that we can use JavaScript libraries likes Lo-Dash in JavaScript for Automation using a simple `require` call! It's now possible, thanks to [browserify](https://github.com/substack/node-browserify).

Using Browserify, you can bundle a Node.js script with all their dependencies to run on a JXA environment. However, some things need to be taken care of:

- No `global` and `window` variable exist, but the global object can be accessed using `this`. Some node modules checks for `global` and `window` instead of `this`.
- The resulting "browserified" script returns a function, which will always be printed when execution finishes.

With that in mind, we can create a command to run a Node.js script like this:

```bash
(echo 'window = this;'; browserify file.js; echo ';ObjC.import("stdlib");$.exit(0)') | osascript -l JavaScript
```

One benefit of this approach is that the resulting script is portable, because all dependencies are bundled up inside a single JavaScript file.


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


### Let's Do It

[npm is a place to host any JavaScript package](http://blog.npmjs.org/post/101775448305/npm-and-front-end-packaging), not just Node packages. Imagine that [JXA-specific modules](https://www.npmjs.org/browse/keyword/jxa) are available on `npm`... You'd be able to `require` a library to use the file system without having to deal with all the Objective-C complexities... something like

```javascript
require('jxa-fs').writeFileSync('/tmp/hello.txt', 'Hello, world!')
```

I've put up a module, [`jxapp`](https://www.npmjs.org/package/jxapp) — which lets you access the [application instance](https://github.com/dtinth/JXA-Cookbook/wiki/Getting-the-Application-Instance) using one line of code, and package up the [alert, confirm, and prompt](https://github.com/dtinth/JXA-Cookbook/wiki/User-Interactions) functions for immediate use — on npm, as an example. Let's use the keyword [__jxa__](https://www.npmjs.org/browse/keyword/jxa) for modules designed to be run on the JXA environment.

Including other files
---------------------

The easiest way to do this is to `eval()` read code. I have not tested speed, but I think the easiest way is to use the Objective-C bridge to read the contents of the file in with `NSFileManager`. You can also use other ways to read files in, but how to call `openForAccess` in JXA has not been figured out yet.

```javascript
ObjC.import('Foundation');
var fm = $.NSFileManager.defaultManager;
var contents = fm.contentsAtPath(path.toString()); // NSData
contents = $.NSString.alloc.initWithDataEncoding(contents, $.NSUTF8StringEncoding);

eval(ObjC.unwrap(contents));
```

### Emulating npm's `require()`

Use this `require()` function, with this code at the top of your script. Any script that needs the function will need this boiler-plate as well. All this does is set up a local structure similar to what a node module might expect as part of the global namespace, then runs `eval()` with the code read via `NSFileManager` via the Objective-C bridge.

```javascript
ObjC.import('Foundation');
var fm = $.NSFileManager.defaultManager;
var require = function (path) {
    var contents = fm.contentsAtPath(path.toString()); // NSData
    contents = $.NSString.alloc.initWithDataEncoding(contents, $.NSUTF8StringEncoding);

    var module = {exports: {}};
    var exports = module.exports;
    eval(ObjC.unwrap(contents));

    return module.exports;
};
```
<div align=right><kbd><strong>
    <a href="Foreword">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Using-JavaScript-for-Automation">next →</a>
</strong></kbd></div>

AppleScript Equivalent
----------------------

In some basic examples, an AppleScript equivalent is provided to help you see how you can translate AppleScript code into JavaScript. AppleScript will be typeset in normal font, with the command name linked to the corresponding documentation, where available. For example:

__AppleScript Equivalent:__ [set volume][] output volume 100

[set volume]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW44

Code Examples
-------------

Most code examples can be experimented in the Script Editor or the REPL. They take this form:

```javascript
Application('iTunes').currentTrack.name()    // <- code
//    => "What He Said (DJ Jireh Remix)"     // <- example result
// OR !! Error message                       // <- example error
```

Coding Style
------------

To ensure consistency throughout this cookbook, this cookbook follows [npm's coding style](https://docs.npmjs.com/misc/coding-style), with these differences:

- Commas come last instead of first
- Use one variable per `var` declaration.
- No space before declaring an anonymous function (e.g. `function() {`).

<div align=right><kbd><strong>
    <a href="Foreword">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Using-JavaScript-for-Automation">next →</a>
</strong></kbd></div>
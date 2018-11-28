<div align=right><kbd><strong>
    <a href="https://github.com/JXA-Cookbook/JXA-Cookbook/wiki/Safari-and-Chrome">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="XML">next →</a>
</strong></kbd></div><br>

OS X 10.10 Script Editor is one of a growing set of OS X and iOS editors in which text and basic editing operations can be scripted in Javascript. This means that we can write code for Script Editor, and reuse it in other editors, by wrapping basic editing functions in a shared set of function names. 

A good basic vocabulary of functions for doing this can be found in iOS Drafts 4, which provides:

```
	// getText()                               getSelectedLineRange()
	// setText(string)                         getSelectedRange()
	// getSelectedText()                       setSelectedRange(start, length)
	// setSelectedText(string)                 getClipboard()
	// getTextInRange(start, length)           setClipboard(string)
	// setTextInRange(start, length, string)
```
By writing Script Editor definitions of these functions, in the form of 
- [a small function library](https://gist.github.com/RobTrew/ca48a04b491449209385), or 
- for inclusion at the head of our script, 

we can begin to add some basic features to Script Editor, like:

- [Toggle comments in selection](https://gist.github.com/RobTrew/29857679b72b2f621130)
- [Indent selected block](https://gist.github.com/RobTrew/5b374bc2ce14863c83dc)
- [Outdent selected block](https://gist.github.com/RobTrew/5fdf9428be3ff05f14f2)
- [Wrap selected line(s) in simple timing code](https://gist.github.com/RobTrew/10586ab15dddaca21881)
- [Beautify code](https://gist.github.com/RobTrew/354163dea706a3090eae)

and also reuse the generic parts of the code in other editors, on OS X and iOS.

We can save these scripts from Script Editor as compiled .scpt scripts, 
and invoke them from a keyboard shortcut manager like KeyBoard Maestro, or FastScripts.

<div align=right><kbd><strong>
    <a href="Safari">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="XML">next →</a>
</strong></kbd></div>
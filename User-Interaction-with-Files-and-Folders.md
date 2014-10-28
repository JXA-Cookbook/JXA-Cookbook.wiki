Path Objects
----------------

Many methods here returns a `Path` object. To convert Path object into string, [call the `.toString()` method on it](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html).


Open File Dialog
----------------

[choose file]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW4

Using the [choose file][] command.

```javascript
app.chooseFile()
app.chooseFile({ withPrompt: 'Please select the first image' })
//    => Path("/Users/dtinth/npm-debug.log")
// OR !! Error on line 1: Error: User canceled.
```

### File Types

```javascript
app.chooseFile({ withPrompt: 'Select the first image', ofType: ['public.jpeg', 'public.png'] })
```

__Note:__ Refer to [UTI Reference](https://developer.apple.com/library/mac/documentation/Miscellaneous/Reference/UTIRef/Articles/System-DeclaredUniformTypeIdentifiers.html#//apple_ref/doc/uid/TP40009259-SW1) for list of file types.


Save File Dialog
----------------

[choose file name]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW5

Use [choose file name][] command.

```javascript
>> app.chooseFileName()
//    => Path("/Users/dtinth/untitled")
```


Choose Folder
-------------

[choose folder]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW6

Use the [choose folder][] command.

```javascript
>> app.chooseFolder()
//    => Path("/Users/dtinth/Screenshots")
```

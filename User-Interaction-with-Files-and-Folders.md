<div align=right><kbd><strong>
    <a href="User-Interactions">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Shell-and-CLI-Interactions">next →</a>
</strong></kbd></div>

[choose file]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW4
[choose file name]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW5
[choose folder]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW6


Path Objects
----------------

Many methods here return a `Path` object. To convert a Path object to a string, [call the `.toString()` method on it](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html).


Open File Dialog
----------------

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

Use [choose file name][] command.

```javascript
>> app.chooseFileName()
//    => Path("/Users/dtinth/untitled")
```


Choose Folder
-------------

Use the [choose folder][] command

```javascript
>> app.chooseFolder()
//    => Path("/Users/dtinth/Screenshots")
```

Get a List of Folder Contents
-----------------------------

The traditional `"System Events"` approach has the merit of simplicity, but using `$.NSFileManager` gives noticeably faster performance.

On my system, starting for comparison with:

```javascript
var strPath = '/usr';
var appSys = Application('System Events'),
lstHarvest = appSys.folders.byName(strPath).diskItems.name();
```

and testing with a few thousand iterations, suggests that we can consistently speed it up by a modest 40% with this slightly baroque approach:

```javascript
var strPath = '/usr';
var fm = $.NSFileManager.defaultManager,
    oURL = $.NSURL.fileURLWithPathIsDirectory(strPath, true),
    lstFiles = ObjC.unwrap(
        fm.contentsOfDirectoryAtURLIncludingPropertiesForKeysOptionsError(
            oURL, [], 1 << 2, null
        )
    ),
    lstHarvest = [];

lstFiles.forEach(function (oItem) {
    lstHarvest.push(
        ObjC.unwrap(oItem.path)
    );
});
```

and by well over 300% with the rather simpler:

```javascript
(function () {

    // listDirectory :: FilePath -> [FilePath]
    function listDirectory(strPath) {
        fm = fm || $.NSFileManager.defaultManager;

        return ObjC.unwrap(
                fm.contentsOfDirectoryAtPathError($(strPath)
                    .stringByExpandingTildeInPath, null))
            .map(ObjC.unwrap);
    }

    var fm = $.NSFileManager.defaultManager;

    return listDirectory('~/Desktop')

})();
```

<div align=right><kbd><strong>
    <a href="User-Interactions">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Shell-and-CLI-Interactions">next →</a>
</strong></kbd></div>
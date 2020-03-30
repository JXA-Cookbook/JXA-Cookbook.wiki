<div align=right><kbd><strong>
    <a href="User-Interactions">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Using-Objective-C-(ObjC)-with-JXA">next →</a>
</strong></kbd></div>

[choose file]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW4
[choose file name]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW5
[choose folder]: https://developer.apple.com/library/mac/documentation/AppleScript/Conceptual/AppleScriptLangGuide/reference/ASLR_cmds.html#//apple_ref/doc/uid/TP40000983-CH216-SW6

### Table of Contents

  1. [Path Objects](#path-objects)
  1. [Open File Dialog](#open-file-dialog)
  1. [File Types](#file-types)
  1. [Save File Dialog](#save-file-dialog)
  1. [Choose Folder](#choose-folder)
  1. [Get a List of Folder Contents](#get-a-list-of-folder-contents)
  1. [Getting Path Info From a Finder Item Object](#getting-path-info-from-a-finder-item-object)
  1. [Copy a File to Pasteboard](#copy-a-file-to-pasteboard)

***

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

***
### Getting Path Info From a Finder Item Object

Apparently there is no direct method or property to get the path to a Finder Item object, so we must resort to using the `url` property, and extracting the path info from it.  Here is a demo script and function to do this.

```javascript
'use strict';
var app = Application.currentApplication()
app.includeStandardAdditions = true

var finderApp = Application("Finder");
var itemList  = finderApp.selection();
var oItem      = itemList[0];
var oItemPaths  = getPathInfo(oItem);

/* --- oItemPaths Object Keys ---
  oItemPaths.itemClass
  oItemPaths.fullPath
  oItemPaths.parentPath
  oItemPaths.itemName
*/

console.log(JSON.stringify(oItemPaths, undefined, 4))

//--- EXAMPLE RESULTS ---
/* {
    "itemClass": "folder",
    "fullPath": "/Users/Shared/Dropbox/SW/DEV/JXA/JXA How To/File Mgt/",
    "parentPath": "/Users/Shared/Dropbox/SW/DEV/JXA/JXA How To",
    "itemName": "File Mgt"
} */

//~~~~~~~~~~~~~~~~~~~ END OF MAIN SCRIPT ~~~~~~~~~~~~~~~~~~~~~

//~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
function getPathInfo(pFinderItem) {    // @Path @Finder @File @Folder
/*      Ver 2.0    2017-08-01
---------------------------------------------------------------------------------
  PURPOSE:  Get Object/Record of Finder Item Path Info
  PARAMETERS:
    • pFinderItem    | object  |  Finder Item object
    
  RETURNS:  Object with these Keys:
              itemClass
              fullPath
              parentPath
              itemName
              
  AUTHOR:  JMichaelTX
—————————————————————————————————————————————————————————————————————————————————
*/

  var itemClass  = pFinderItem.class();  // returns "folder" if item is a folder.
  var itemURL = pFinderItem.url();
  var fullPath  = decodeURIComponent(itemURL).slice(7);
  
  //--- Remove Trailing "/", if any, to handle folder item ---
  var pathElem  = fullPath.replace(/\/$/,"").split('/')
  
  var itemName   = pathElem.pop();
  var parentPath = pathElem.join('/');
  
  return {
    itemClass:   itemClass,
    fullPath:    fullPath,
    parentPath:  parentPath,
    itemName:    itemName
  };
  
} //~~~~~~~~~~~~~~~ END OF function getPathInfo ~~~~~~~~~~~~~~~~~~~~~~~~~


```

***
### Copy a File to Pasteboard

You can copy anything to clipboard including binary data, but if you want this content to be pasted in somewhere like Finder as a file, then you must copy the *path*, not the contents. See below:

```javascript
ObjC.import('AppKit');

/** @param {string} path */
function copyPathToClipboard(path) {
  const pasteboard = $.NSPasteboard.generalPasteboard
  pasteboard.clearContents
  return pasteboard.setPropertyListForType($([path]), $.NSFilenamesPboardType))
}
```

<div align=right><kbd><strong>
    <a href="User-Interactions">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Using-Objective-C-(ObjC)-with-JXA">next →</a>
</strong></kbd></div>


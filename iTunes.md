<div align=right><kbd><strong>
    <a href="Importing-Scripts">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Messages">next →</a>
</strong></kbd></div>

Play, Pause and Stop
--------------------

__AppleScript Equivalent:__ tell application "iTunes" to play

```javascript
Application('iTunes').play()
Application('iTunes').pause()
Application('iTunes').stop()
```


Getting the Player Position
-------------------------

```javascript
Application('iTunes').playerPosition()
//    => 12.345678993460083 (seconds)
```


Getting the Current Track: An Example of Specifier vs Property Access
---------------------------------------------------------------------

__First example:__

```javascript
var track = Application('iTunes').currentTrack
//    => Application("iTunes").currentTrack

track.name()
track.artist()
track.album()
track.duration()
```

__Second example:__

```javascript
var track = Application('iTunes').currentTrack()
//    => Application("iTunes").sources.byId(73).userPlaylists.byId(2090).fileTracks.byId(2093)

track.name()
track.artist()
track.album()
track.duration()
```

Note the `()` after `currentTrack`. Both examples work. What is the difference (in behavior) between these two examples?

The first example stores an __object specifier__ for current track in the variable; it's like a symbolic reference that points to the playing song. That means `track.name()` will always return the name of the playing song.

The second example actually accesses the property, so you get the actual track object back. Even if you change the song, the `track` variable still points to the song played when you called `.currentTrack()`.

Searching for Track in Library
-------------------------
```javascript
iTunes.playlists.whose( { name: "Library" } )[0].fileTracks.whose( { name: { _contains: 'Awesome' } } );
```

Sync the plugged in device (iPhone/iPod/iPad)
---------------------------------------------
Please see [[Security|System-Events#security]] before trying this. There is nothing bad here, but there are extra steps necessary to make this code work. Also, make sure iTunes is running.

```javascript
var itunes = Application('iTunes')
itunes.activate()

var se = Application('System Events')
var proc = se.processes.byName('iTunes')
var fileMenu = proc.menuBars[0].menuBarItems.byName('File')
var devicesMenu = fileMenu.menus[0].menuItems.byName('Devices')
var items = devicesMenu.menus[0].menuItems()

// The menu item name here is dynamic, so using byName() will not work
// The menu item will only be enabled if a *single* device is plugged in and it is not busy
for (var i = 0, j < items.length; i < j; i++) {
    if (items[i].enabled() && /^Sync /.test(items[i].title())) {
        items[i].click()
    }
}
```

Check for app updates using a button
------------------------
```javascript
var itunes = Application('iTunes')
itunes.activate()

var se = Application('System Events')
var proc = se.processes.byName('iTunes')

// Use the windows() properties to get the main window; most apps only have one
var win = proc.windows[0]
// Use the .byName() method to get the exact button by text value (this is not compatible with non-English environments)
var button = win.buttons.byName("Check for Updates")
// Click the button
button.click()
```

<div align=right><kbd><strong>
    <a href="Importing-Scripts">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Messages">next →</a>
</strong></kbd></div>
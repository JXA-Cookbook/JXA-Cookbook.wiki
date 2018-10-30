<div align=right><kbd><strong>
    <a href="System-Events">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Script-Editor">next →</a>
</strong></kbd></div>

Running Arbitrary JavaScript
----------------------------

```javascript
var safari = Application('Safari')
safari.doJavaScript('alert("Hello!")', { in: safari.windows[0].currentTab })
```

### Chrome

You must allow JavaScript from Apple Events under _View_ > _Developer_ > _Allow JavaScript from Apple Events_.

```javascript
const chrome = Application('Google Chrome')
const currentTab = chrome.windows[0].activeTab()
currentTab.execute({javascript: 'alert("Hello")'})
```

Safari: Creating a new tab in the front window
--------------------------------------

```javascript
function run() {
    var appSafari = Application('Safari'),
        winFront = appSafari.windows[0],
        lstTabs = winFront.tabs,
        iTab = lstTabs.push(new appSafari.Tab())-1,
        oTab = lstTabs[iTab];
    
    return oTab;			
}

// Application("Safari").windows.at(0).tabs.at(4)
```

<div align=right><kbd><strong>
    <a href="System-Events">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Script-Editor">next →</a>
</strong></kbd></div>
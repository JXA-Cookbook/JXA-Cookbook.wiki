Running Arbitrary JavaScript
----------------------------

```javascript
var safari = Application('Safari')
safari.doJavaScript('alert("Hello!")', { in: safari.windows[0].currentTab })
```
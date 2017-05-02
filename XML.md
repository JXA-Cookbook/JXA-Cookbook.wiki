<div align=right><kbd><strong>
    <a href="Script-Editor">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Examples">next →</a>
</strong></kbd></div>

Using NSXML XQuery from JXA
---------------------------

Simple demo - [querying across a folder-full of OPML files](https://github.com/RobTrew/txtquery-tools/blob/master/Yosemite%20Javascript%20XQuery%20demo/readme.md)


Parsing a local OPML file to a JSON outline
-------------------------------------------

```javascript
function run() {
	var app = Application.currentApplication();
	app.includeStandardAdditions = true;
	
	function readTextFromFile(strPath) {
    	return $.NSString.stringWithContentsOfFile(strPath);
	}
	
	var strPath = (
			app.chooseFile({withPrompt: "Choose OPML file:"})
		).toString(), // Path → String
		strXML = strPath ? readTextFromFile(strPath) : '';
		
	if (!strXML) return;
	
	// JSExport convention:
	// The letter following each ":" is capitalized, and then the ":"s are removed:
	// initWithXMLString:options:error: --> initWithXMLStringOptionsError
	var oXMLDoc1 = $.NSXMLDocument.alloc.initWithXMLStringOptionsError(strXML, 0, null),
		oRoot = oXMLDoc1.rootElement,
		oBody = ObjC.unwrap(oRoot.children)[1],
		lstOutline =  ObjC.unwrap(oBody.children),
		lstParse, strJSON;
	
	function parseOPML(lst) {
		var lstParse=[], oNode, dctNode, lstChiln;
			
		for (var i = 0, lng=lst.length; i<lng; i++) {
			oNode = lst[i];
			dctNode = {};
			dctNode.txt = ObjC.unwrap(oNode.attributeForName('text').stringValue);
			lstChiln = ObjC.unwrap(oNode.children);
			if (lstChiln && lstChiln.length)
				dctNode.chiln = parseOPML(lstChiln);
			lstParse.push(dctNode);
		}
		return lstParse;
	}
	
	lstParse = parseOPML(lstOutline);
	strJSON = JSON.stringify(lstParse,null, 2);
	app.setTheClipboardTo(strJSON);
	return strJSON;
}
```

For a slightly fuller version, which parses all OPML outline attributes (not just 'text'), see:
[Parse OPML in OS X 10.10 JXA using $.NSXMLDocument](https://gist.github.com/RobTrew/885ae95bedf369c613f2)

<div align=right><kbd><strong>
    <a href="Script-Editor">← previous</a>
    · · · · · · · · · · · · · ·
    <a href="Examples">next →</a>
</strong></kbd></div>
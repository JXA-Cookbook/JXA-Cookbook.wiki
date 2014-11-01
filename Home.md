JavaScript for Automation Cookbook
==================================

JavaScript for Automation is a new thing in Mac OS X Yosemite.
It allows you to control applications using JavaScript language. How awesome!

However, [its documentation](https://developer.apple.com/library/mac/releasenotes/InterapplicationCommunication/RN-JavaScriptForAutomation/index.html) covers the basics of using JavaScript to interact with the Open Scripting Architecture.
For many tasks in scripting, there's a lot to figure out, and many different documentations to refer to.

So I created this JavaScript for Automation cookbook that features a lot of examples.
Where it makes sense, I try to link to the official documentation as much as possible so you can dive deeper.

Table of Contents
------------------

* [[Conventions Used in This Cookbook]] <span data-toc-begin="Conventions-Used-in-This-Cookbook"></span>
    * [[AppleScript Equivalent|Conventions-Used-in-This-Cookbook#applescript-equivalent]]
    * [[Code Examples|Conventions-Used-in-This-Cookbook#code-examples]]
    * [[Coding Style|Conventions-Used-in-This-Cookbook#coding-style]]<span data-toc-end></span>
* [[Using JavaScript for Automation]] <span data-toc-begin="Using-JavaScript-for-Automation"></span>
    * [[The Easiest Way|Using-JavaScript-for-Automation#the-easiest-way]]
    * [[Running the REPL (read-eval-print-loop)|Using-JavaScript-for-Automation#running-the-repl-read-eval-print-loop]]
    * [[Creating a Shebang Script|Using-JavaScript-for-Automation#creating-a-shebang-script]]
    * [[Creating a Mac OS X Service|Using-JavaScript-for-Automation#creating-a-mac-os-x-service]]
    * [[Invoking JXA from Shell Scripts|Using-JavaScript-for-Automation#invoking-jxa-from-shell-scripts]]<span data-toc-end></span>
* [[ES6 Features in JXA]] <span data-toc-begin="ES6-Features-in-JXA"></span>
    * [[splats|ES6-Features-in-JXA#splats]]
    * [[Array and Object Destructuring|ES6-Features-in-JXA#array-and-object-destructuring]]<span data-toc-end></span>
* __Important:__ [[Getting the Application Instance|Getting the Application Instance]] <span data-toc-begin="Getting-the-Application-Instance"></span><span data-toc-end></span>
* [[User Interactions]] <span data-toc-begin="User-Interactions"></span>
    * [[alert|User-Interactions#alert]]
    * [[prompt|User-Interactions#prompt]]
    * [[confirm|User-Interactions#confirm]]
    * [[Choose from list|User-Interactions#choose-from-list]]
    * [[Displaying Notifications|User-Interactions#displaying-notifications]]<span data-toc-end></span>
* [[User Interaction with Files and Folders]] <span data-toc-begin="User-Interaction-with-Files-and-Folders"></span>
    * [[Path Objects|User-Interaction-with-Files-and-Folders#path-objects]]
    * [[Open File Dialog|User-Interaction-with-Files-and-Folders#open-file-dialog]]
    * [[Save File Dialog|User-Interaction-with-Files-and-Folders#save-file-dialog]]
    * [[Choose Folder|User-Interaction-with-Files-and-Folders#choose-folder]]<span data-toc-end></span>
* [[Shell and CLI Interactions]] <span data-toc-begin="Shell-and-CLI-Interactions"></span>
    * [[Running Shell Scripts|Shell-and-CLI-Interactions#running-shell-scripts]]
    * [[Setting Exit Code|Shell-and-CLI-Interactions#setting-exit-code]]<span data-toc-end></span>
* [[Exotic Recipes]] — various hacks and cool stuff <span data-toc-begin="Exotic-Recipes"></span>
    * [[Suppressing osascript's Last Statement Result|Exotic-Recipes#suppressing-osascripts-last-statement-result]]
    * [[Using CoffeeScript|Exotic-Recipes#using-coffeescript]]
    * [[Requiring Other CommonJS and Node.js Modules Using Browserify|Exotic-Recipes#requiring-other-commonjs-and-nodejs-modules-using-browserify]]<span data-toc-end></span>
* Application-Specific Recipes
  * [[iTunes]] <span data-toc-begin="iTunes"></span>
    * [[Play, Pause and Stop|iTunes#play-pause-and-stop]]
    * [[Getting the Player Position|iTunes#getting-the-player-position]]
    * [[Getting the Current Track: An Example of Specifier vs Property Access|iTunes#getting-the-current-track-an-example-of-specifier-vs-property-access]]<span data-toc-end></span>
* [[Examples]] <span data-toc-begin="Examples"></span>
    * [[Finder|Examples#finder]]
    * [[iPhoto|Examples#iphoto]]
    * [[Miscellaneous|Examples#miscellaneous]]
    * [[More Examples|Examples#more-examples]]<span data-toc-end></span>
* [Related Resources](#related-resources)


Related Resources
-----------------

* [Building OS X Apps with JavaScript](http://tylergaw.com/articles/building-osx-apps-with-js) by [Tyler Gaw](http://tylergaw.com/) &mdash; this tutorial guides you to create a Mac OS X application using the Objective-C bridge.
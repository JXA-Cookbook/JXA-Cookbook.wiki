<div align=right><kbd><strong>
    · · · · · · · · · · · · · · ·
    <a href="./Foreword">start reading →</a>
</strong></kbd></div>

JavaScript for Automation Cookbook
==================================

JavaScript for Automation is a new feature in OS X Yosemite.
It lets you control applications and the operating system using JavaScript language.


Table of Contents
------------------

* [[Foreword]] <span data-toc-begin="Foreword"></span>
    * [[Contributions Welcome|Foreword#contributions-welcome]]<span data-toc-end></span>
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
    * [[Checking that an application is running before using Application()|Getting-the-Application-Instance#checking-that-an-application-is-running-before-using-application]]<span data-toc-end></span>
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
* [[Using Objective C (ObjC) with JXA]] <span data-toc-begin="Using-Objective-C-(ObjC)-with-JXA"></span>
    * [[ObjC bridge - The Fundamentals|Using-Objective-C-(ObjC)-with-JXA#jxa-objc-bridge---the-fundamentals]]
<span data-toc-end></span>
* [[Shell and CLI Interactions]] <span data-toc-begin="Shell-and-CLI-Interactions"></span>
    * [[Running Shell Scripts|Shell-and-CLI-Interactions#running-shell-scripts]]
    * [[Arguments|Shell-and-CLI-Interactions#arguments]]
    * [[Accessing the environment|Shell-and-CLI-Interactions#accessing-the-environment]]
    * [[Setting Exit Code|Shell-and-CLI-Interactions#setting-exit-code]]<span data-toc-end></span>
* [[Importing Scripts]] from Other Files<span data-toc-begin="Importing-Scripts"></span>
    * [[JXA Libraries|Importing-Scripts#jxa-libraries]]
    * [[CommonJS + Browserify|Importing-Scripts#commonjs--browserify]]
    * [[Executing an Arbitrary JavaScript File|Importing-Scripts#executing-an-arbitrary-javascript-file]]<span data-toc-end></span>
* Application-Specific Recipes
  * [[iTunes]] <span data-toc-begin="iTunes"></span>
    * [[Play, Pause and Stop|iTunes#play-pause-and-stop]]
    * [[Getting the Player Position|iTunes#getting-the-player-position]]
    * [[Getting the Current Track: An Example of Specifier vs Property Access|iTunes#getting-the-current-track-an-example-of-specifier-vs-property-access]]
    * [[Sync the plugged in device (iPhone/iPod/iPad)|iTunes#sync-the-plugged-in-device-iphoneipodipad]]<span data-toc-end></span>
  * [[Keynote]] <span data-toc-begin="Keynote"></span><span data-toc-end></span>
  * [[Messages|Messages]] <span data-toc-begin="Messages"></span>
    * [[Sign in and out of accounts|Messages#sign-in-and-out-of-accounts]]<span data-toc-end></span>
  * [[System Events]] <span data-toc-begin="System-Events"></span>
    * [[Sending Keystrokes|System-Events#sending-keystrokes]]
    * [[Start the Screen Saver|System-Events#start-the-screen-saver]]
    * [[Toggle Menu Bar Visibility|System-Events#start-the-screen-saver]]
    * [[Network: Connecting to a VPN or Other Network Service|System-Events#network-connecting-to-a-vpn-or-other-network-service]]
    * [[Menu items|System-Events#menu-items]]
    * [[Clicking menu items|System-Events#clicking-menu-items]]<span data-toc-end></span>
    <span data-toc-end></span>
  * [[Safari & Chrome|Safari-and-Chrome]] <span data-toc-begin="Safari"></span>
    * [[Running Arbitrary JavaScript|Safari-and-Chrome#running-arbitrary-javascript]]<span data-toc-end></span>
* [[Examples]] <span data-toc-begin="Examples"></span>
    * [[Finder|Examples#finder]]
    * [[iPhoto|Examples#iphoto]]
    * [[Keynote|Examples#keynote]]
    * [[Miscellaneous|Examples#miscellaneous]]
    * [[More Examples|Examples#more-examples]]<span data-toc-end></span>
* [Related Resources](#related-resources)


Related Resources
-----------------

* [Getting Started with JavaScript for Automation on Yosemite ](http://www.macstories.net/tutorials/getting-started-with-javascript-for-automation-on-yosemite/) by [Alex Guyot](http://www.macstories.net/author/alexguyot/) &mdash; basic guide to automating OS X in two ways: calling methods from AppleScript dictionary, UI automations.
* [Building OS X Apps with JavaScript](http://tylergaw.com/articles/building-osx-apps-with-js) by [Tyler Gaw](http://tylergaw.com/) &mdash; this tutorial guides you to create a Mac OS X application using the Objective-C bridge.
* [JXA Resources](https://gist.github.com/JMichaelTX/d29adaa18088572ce6d4) by [JMichaelTX](https://gist.github.com/JMichaelTX) &mdash; A fairly comprehensive list of JXA resources. 

<div align=right><kbd><strong>
    · · · · · · · · · · · · · · ·
    <a href="./Foreword">start reading →</a>
</strong></kbd></div>
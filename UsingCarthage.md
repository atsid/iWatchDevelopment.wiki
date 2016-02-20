[QRCode](https://github.com/aschuch/QRCode) is a simple, 3 Swift file framework that creates QR codes from data.  You could just go to the repository and download the 3 Swift files and add them to your project.  That's no fun and neglects a nice opportunity to work with package managers that would be integral to any real project of significance. Enter '[Carthage](https://github.com/Carthage/Carthage)'.

### Install Carthage; A simple, decentralized dependency manager for Cocoa

Think of Carthage as you would [Homebrew](http://brew.sh/) for the Mac, [Bower](http://bower.io/) and [npm](https://www.npmjs.com/) for JavaScript, only this tool is devoted to easing installation of Xcode project dependencies.

[Installing Carthage](https://github.com/Carthage/Carthage#installing-carthage) lists a couple of ways to install it. I favor Homebrew for installation of CLI tools:
     
```
% brew update; brew install carthage
% carthage version
0.14.0
```

Now that the tool itself is there, it's time to list the library framework to be downloaded and installed to support your project. The list of frameworks are listed in a file named ```Cartfile``` in the root of your project.  Change directory to where your project's ```FlightWatch.xcodeproj``` is located. Then create and edit that file:
 
```
 % touch Cartfile
 % open -a Xcode Cartfile
```
 
 An add the following, single line articulating our interest to download the QRCode framework:
 
 ```github "aschuch/QRCode"```, then save and close the Cartfile.
 
 To start download and build of the framework, update and build for iOS:
 
``` 
% carthage update --platform iOS  
*** Cloning QRCode
*** Checking out QRCode at "0.5"
*** xcodebuild output can be found in /var/folders/0q/776ls5111j39m0_qh4vyy2rh2wwwtg/T/carthage-xcodebuild.gZMKOE.log
*** Building scheme "QRCode" in Example.xcodeproj
```
 
```'cathage update'``` in the project root directory created a sub-directory named ```Carthage``` AND a file named ```Carthage.resolved```.  The later ```Carthage.resolved``` and the ```Cartfile``` you created and edited should be checked into your source code repository.  The ```Carthage``` directory really shouldn't.  So, for git(1), you should add ```\Carthage``` to your ```.gitignore``` file in the same root directory.
 
Not done yet. The framework that was build now has to be dragged into your Xcode project.

Within Xcode with the watch project open, click the ```FlightWatch``` project at the top of the Project Navigator. Choose the ```General``` tab at the top, and scroll down to the ```Linked Frameworks and Libraries``` section at the bottom.  Click the ```+``` below the list of frameworks. A popup presenting the available frameworks that are shipped with Xcode will be presented.  Click the [Add Other ...] button and navigate into the ```Carthage``` directory until you drill into ```Carthage/Build/iOS```.  Select ```QRCode.framework``` and click the [Open] button at the bottom.

This tells Xcode to link your app to these frameworks, allowing you to make use of them in your own code.

[![Add QRCode FM](media/AddQRCodeFM.png)](https://youtu.be/SaRi86eRFRc)

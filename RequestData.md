# Request Flight Data from iOS

## Intro

You may have experimented a bit in the previous section (Bravo, YOU!).  If you would like to start this section a known-to-work location that represents all the steps up to this point in the tutorial, checkout the `'origin/PartTwo'` branch from [iWatchDevelopment repository](https://github.com/atsid/iWatchDevelopment) This section of the tutorial assumes that base. 

This section will setup the basic communication between the iOS app and the iWatch App. Each time the iWatch FlightWatch App activates, it will request a (random) different set of flight from the iOS App. A more dynamic interaction will follow in subsequent sections. This departs from the referenced tutorial that this tutorial is based. The reference demonstrates how to build data into the watch.  I wanted to avoid that precedence in favor of having all data requested from the iOS App by the watch when needed.  
  
## Go!

### Sample Data

We are going to simulate flight data mocking it into a JSON file for the iOS App to parse in and send to the watch.

Download the [Flights.json](data/Flights.json) file and then drag it into the FlightWatch iOS Assents.xcassets folder:

[![AddFlightsJSON](media/AddFlightJSON.gif)](https://www.youtube.com/watch?v=UgKTEYybJCk)


### Add Framework to Generate QR Codes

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
                                                                                          In the Carthage Finder window, navigate into Build\iOS. Now, drag both Alamofire.framework and SwiftyJSON.framework into the Linked Frameworks and Libraries section in Xcode:
                                                                                           
Carthage's mantra is that you use the tool to download and build the framework, the resultant ```.framework``` directory can be copied into any project you desire.  So, not only is it wise
### Add WatchConnectivity Framework

Open the project’s `General` settings and click the add button under `Linked Frameworks and Libraries`. Then enter `WatchConnectivity` and select the framework:

[
![Add WatchConnectivity FM](media/AddWatchConnectivityFM.png)
](https://youtu.be/y2nPPtL_YuI)

### Establish communication channels between iOS App and WatchKit App

#### Add a WCSession to FlightWatch iOS AppDelegate

In the AppDelegate class, import the WatchConnectivity class and add a declaration to implement the WCSessionDelegate protocol:

[
![Add WSSession to iOS ViewController](media/AddWSSessionToiOSViewController.png)
](https://youtu.be/AuK13L7e2LA)

```
import WatchConnectivity

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate, WCSessionDelegate {
```

Just like you created a ```flight``` property and property observer in the previous section, you are going to create ```session``` property and a property observer that performs initialization on the session when it is created.  This fits nicely since the session isn't created until the iOS App is finished launching: 

```
    // Session property and it's observer.
    var session: WCSession? {
        didSet {
            if (WCSession.isSupported()) {
                if let session = session {
                    session.delegate = self
                    session.activateSession()
                }
            }
        }
    }
```

The application() function is already available, just add the ```if (WCSession.isSupported())``` block to it.  Once the session property is assigned, the observer above does the rest:

```
    func application(application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool
    {
        // Override point for customization after application launch.
        if (WCSession.isSupported()) {
            session = WCSession.defaultSession()
        }
        return true
    }
```

Great!  Gotta session.  On that session, the AppDelegate needs to respond to a request from the watch for data and send the flight data whenever the iOS App starts.

## Update Application Context at iOS App Launch

In the AppDelegate class, add to the following to the existing ```applicationDidBecomeActive()``` which will send the flight data read from the JSON file and update the context shared with watch.

```
    func applicationDidBecomeActive(application: UIApplication) {
        // Restart any tasks that were paused (or not yet started) while the application
        was inactive. If the application was previously in the background, optionally refresh the        user interface.
        
        if (WCSession.isSupported()){
            let asset = NSDataAsset(name: "Flights", bundle: NSBundle.mainBundle())
            do {
                let json = try? NSJSONSerialization.JSONObjectWithData(asset!.data, options: NSJSONReadingOptions.AllowFragments),
                initialFlightIndex = Int(arc4random_uniform(UInt32(14)))
                
                guard let flights = json as? NSArray
                    else {
                        return;
                    }

                // Update watch with flights and index into the flights for
                // the initial flight to show on the watch.
                try session?.updateApplicationContext([
                    "flights" : flights,
                    "initialFlightIndex" : initialFlightIndex])
            }
            catch let error as NSError {
                NSLog("Updating the context failed: " + error.localizedDescription)
            }
        }
    }
```

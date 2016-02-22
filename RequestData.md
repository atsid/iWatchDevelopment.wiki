# Request Flight Data from iOS

## Intro

You may have experimented a bit in the previous section (Bravo, YOU!).  If you would like to start this section a known-to-work location that represents all the steps up to this point in the tutorial, checkout the `'origin/PartTwo'` branch from [iWatchDevelopment repository](https://github.com/atsid/iWatchDevelopment) This section of the tutorial assumes that base. 

This section will setup the basic communication between the iOS app and the iWatch App. Each time the iWatch FlightWatch App activates, it will request a (random) different set of flight from the iOS App. A more dynamic interaction will follow in subsequent sections. This departs from the referenced tutorial that this tutorial is based. The reference demonstrates how to build data into the watch.  I wanted to avoid that precedence in favor of having all data requested from the iOS App by the watch when needed.  
  
## Go!

### Sample Data

We are going to simulate flight data mocking it into a JSON file for the iOS App to parse in and send to the watch.

Download the [Flights.json](data/Flights.json) file and then drag it into the FlightWatch iOS Assents.xcassets folder:

[![Add Flights JSON](media/AddFlightJSON.gif)](https://www.youtube.com/watch?v=UgKTEYybJCk)


### Add Framework to Generate QR Codes

When Xcode deals with pre-compiled Swift files, reconsider [Using Carthage](UsingCarthage)...  In the meantime, go to [QRCode's GitHub](https://github.com/aschuch/QRCode), download zipped project.  In that project, snag the 3 swift files therein and drag them into the ```FlightWatch``` iOS project.

[
![Add QRcode Swift Files](https://j.gifs.com/82o1kL.gif)
](https://youtu.be/qIQXsH-DoC4)

<iframe src="http://gifs.com/embed/82o1kL" frameborder="0" scrolling="no" width='422' height='270' style="-webkit-backface-visibility: hidden;-webkit-transform: scale(1);" ></iframe>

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

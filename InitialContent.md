# Add Content to Project

For this section, we will start leveraging the iWatchDevelopment repository instead of the project you created from scratch in Base Project Setup](BaseProjectSetup). The `'master/origin'` branch will contain an identical project to that which you were instructed to create in that initial section.  This section of the tutorial will commence from that *'known'* point. 

Open Xcode and at the invite, select the **'Check out existing project'** option. When the **Check Out** dialog pops open, enter one of the following protocol addresses to pull the iWatchDevelopment repository:

* HTTPS: https://github.com/atsid/iWatchDevelopment.git
* SSH: git@github.com:atsid/iWatchDevelopment.git

[![Check out from Xcode](media/Check_Out.png)](https://youtu.be/CGnPuS2vde4)

Test run the iWatch simulation yourself as shown in the video to make sure everything is working for you as expected.

## House Cleaning

Not all the default, generated code is of value to this simple project. We are going to create our own 'InterfaceController', so delete the generated one within the WatchKit Extensions group:

![Delete InterfaceController.swift](media/Delete%20InterfaceController.png)

Next, from the `WatchKit App` group, open up `Interface.storyboard`, select the only interface controller that’s in there, and hit backspace to delete it. This should leave you with an empty storyboard for the watch.

[![Delete SB Controller](media/Delete%20SB%20Controller.png)](https://youtu.be/nvHuUi4E5Kg)

## Add InterfaceController to WebKit App Storyboard

[![Add InterfaceController to Storyboard](media/AddInterfaceControllerToWebKitApp.png)](https://youtu.be/APulgl_drIs)

Open Watch\Interface.storyboard, and drag an Interface Controller from the Object Library onto the storyboard canvas. With the interface controller selected, open the Attributes Inspector and set Identifier to Flight and check Is Initial Controller:

## Add WatchConnectivity Framework

Open the project’s `General` settings and click the add button under `Linked Frameworks and Libraries`. Then enter `WatchConnectivity` and select the framework:

[![Add WatchConnectivity FM](media/AddWatchConnectivityFM.png)](https://youtu.be/y2nPPtL_YuI)

### Establish communication from iOS App to WatchKit App

#### Add a WCSession to FlightWatch iOS ViewController

In the ViewController class, import the WatchConnectivity class and add a declaration to implement the WCSessionDelegate protocol:

[![Add WSSession to iOS ViewController](media/AddWSSessionToiOSViewController.png)](https://youtu.be/AuK13L7e2LA)

#### Create new FlightWatch FlightInterfaceController

The origonal Watch ViewController was 'cleaned up' above.  Let's create a new one that is specialized for this app.

##### Creating the FlightInterfaceController
Right-click on the Watch Extension group in the Project Navigator and choose `New File…`. In the dialog that appears select `watchOS\Source\WatchKit Class` and click Next. Name the new class `FlightInterfaceController`, and make sure it’s subclassing `WKInterfaceController` and that Language is set to `Swift`.

##### Specialize the FlightInterfaceController

Now add the code that specializes the new controller for Flight operations and establishing communication with the iOS App:

[![Add FlightInterfaceController](media/AddNewFlightInterfaceController.png)](https://youtu.be/0ZfxUej0PeA)


```
import WatchConnectivity

class ViewController: UIViewController, WCSessionDelegate {
```

We’re not actually going to implement any of the WCSessionDelegate methods in this class, but we need to have a delegate to activate the session.

Next, add a property to hold our WatchConnection session:

```
    var watchSession : WCSession?
```
Then initialize and activate this session in your viewDidLoad method:

```
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.

        /*
         * If this device can support a WatchConnectivity session,
         * obtain a session and activate.
         *
         * It isn't usually recommended to put this in viewDidLoad, 
         * we're only doing it here to keep the app simple
         *
         * Note: Even though we won't be receiving messages in the View Controller,
         * we still need to supply a delegate to activate the session
         */
        if(WCSession.isSupported()){
            watchSession = WCSession.defaultSession()
            watchSession!.delegate = self
            watchSession!.activateSession()
        }
    }
```
It’s important to note that activating the session in viewDidLoad can result in the session not being created if your app is launched in the background. Hence in real-world apps you would want to put this code on a path you can guarantee will be executed even if your app launches in the background.

##### Add Flight.swift Module to FlightWatch WatchKit Extensions Group

Download this [Flight.swift file](code/Flight.swift) to add to FlightWatch WatchKit Extensions Group.

[![Add Flight Module](media/AddFlightModule.png)](https://youtu.be/xrPp5iBxVhA)

## Add Icon Asset

Download this icon:
 
 ![ATS A 80x70](media/ATS%20A%2080x70.png)
   
This icon is going to be shown on the initial screen. From [Apple's Programming Guide](https://developer.apple.com/library/ios/documentation/General/Conceptual/WatchKitProgrammingGuide/index.html); [Watch App Architecture](https://developer.apple.com/library/ios/documentation/General/Conceptual/WatchKitProgrammingGuide/DesigningaWatchKitApp.html), we know that the group assets that this icon belongs is the FlightWatch App group:
 
 ![App Assents](media/App%20Assets_xcassets.png)
 
 Add the icon to the project project's assets:

 [![Add App Asset](media/Add%20App%20Asset.png)](https://youtu.be/VF81Ai9WoSs)
 
## Add Mock Test Data
 
One would expect that data for you app would be obtained from a web service via your iPhone.

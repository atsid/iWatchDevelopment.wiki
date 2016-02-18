## Add WatchConnectivity Framework

Open the project’s `General` settings and click the add button under `Linked Frameworks and Libraries`. Then enter `WatchConnectivity` and select the framework:

[
![Add WatchConnectivity FM](media/AddWatchConnectivityFM.png)
](https://youtu.be/y2nPPtL_YuI)

### Establish communication from iOS App to WatchKit App

#### Add a WCSession to FlightWatch iOS ViewController

In the ViewController class, import the WatchConnectivity class and add a declaration to implement the WCSessionDelegate protocol:

[
![Add WSSession to iOS ViewController](media/AddWSSessionToiOSViewController.png)
](https://youtu.be/AuK13L7e2LA)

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

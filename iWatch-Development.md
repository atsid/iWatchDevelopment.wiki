# Base Project Setup

Download [XCode](https://itunes.apple.com/us/app/xcode/id497799835?mt=12) from Apps.app. 

> *It is recommended that for the current XCode on Apps.app, you install on 10.10+ (Yosemite and above).*

When creating an app for watchOS, you are actually creating at app for both the watch **AND** the iOS app designated to work with the watch app.

[![Create New Watch App](media/NewWatchProject.png)](https://youtu.be/rS0dlkC-RCY)

There are currently 2 different sized of iWatches: 1) 38mm, 2) 42mm. A real world app should accommodate both equally well, but it is probably best to start with the size watch you own.

In Xcode, select Window\Devices (⇧-⌘-2) to bring up the device manager, and then click the + icon in the lower left corner.

![Create iPhone6 + 42mm iWatch Device](media/Devices.png)

In the dialog box that pops up, name the simulator iPhone 6 – 42mm, change Device Type to iPhone 6, change Paired Apple Watch to Apple Watch – 42mm (watchOS 2.0) and click **[Create]**.

![Select Simulation Device to Run](media/SelectSimulationDevice.png)

*Click ▶ button to 'play' simulation.*

![Play Simulation Device](media/PlaySimulation.png)

The iWatch simulation will be a black with current time shown; the iPhone app will be white as no content as been added as yet.

[![Create New Watch App](media/InitialSimulation.png)](media/NewWatchProject.png)](https://youtu.be/zX6ysHJbHX0)
)

Look to menu in simulator for hardware things to do to the watch.

An account is needed if you are going to deploy your app to an actual device instead of just developing using Xcode device simulation.  Open Setting/Accounts to add account using your iCloud account (free!):

![Create New Account](media/AddAccount.png).


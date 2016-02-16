# Base Project Setup
> *Don't pull the related iWatchDevelopment project yet. In due time...*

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

[![Play initial simulation](media/InitialSimulation.png)](https://youtu.be/zX6ysHJbHX0)

Back in Xcode, note in the left panel that there are two related 'groups' to a iWatch app:
 
![Two iWatch Groups](media/WatchFolders.png)

[Apple's Programming Guide](https://developer.apple.com/library/ios/documentation/General/Conceptual/WatchKitProgrammingGuide/index.html) has a [nice section](https://developer.apple.com/library/ios/documentation/General/Conceptual/WatchKitProgrammingGuide/DesigningaWatchKitApp.html) explaining this relationship and how they relate to the an iWatch's lifecycle where the Watch App group holds the code that initiates the app and the WebKit Extension activates after the initial screen is presented:
 
 ![WatchApp and Watch Kit Extension](media/WatchAppWatchKitExt.png)

Look to the iWatch Simulator's Hardware menu interact with the simulation.

An account is needed if you are going to deploy your app to an actual device instead of just developing using Xcode device simulation.  Open Setting/Accounts to add account using your iCloud account (free!):

![Create New Account](media/AddAccount.png).


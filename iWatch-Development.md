
Download XCode from Apps.app. 

> *It is recommended that for the current XCode on Apps.app, you install on 10.10+ (Yosemite and above).*

When creating an app for watchOS, you are actually creating at app for both the watch **AND** the iOS app designated to work with the watch app.

[![Create New Watch App](media/NewWatchProject.png)](https://youtu.be/rS0dlkC-RCY)

There are currently 2 different sized of iWatches: 1) 38mm, 2) 42mm. A real world app should accommodate both equally well, but it is probably best to start with the size watch you own.

An account is needed if you are going to deploy your app to an actual device instead of just developing using Xcode device simulation.  Open Setting/Accounts to add account using your iCloud account (free!):

![Create New Account](media/AddAccount.png).

Look to menu in simulator for hardware things to do to the watch.

In Xcode, select Window\Devices to bring up the device manager, and then click the + icon in the lower left corner.

In the dialog box that pops up, name the simulator iPhone 6 – 42mm, change Device Type to iPhone 6, change Paired Apple Watch to Apple Watch – 42mm (watchOS 2.0) and click Create:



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

## Add Icon Asset

Download this icon:
 
 ![ATS A 80x70](media/ATS%20A%2080x70.png)
   
This icon is going to be shown on the initial screen. From [Apple's Programming Guide](https://developer.apple.com/library/ios/documentation/General/Conceptual/WatchKitProgrammingGuide/index.html); [Watch App Architecture](https://developer.apple.com/library/ios/documentation/General/Conceptual/WatchKitProgrammingGuide/DesigningaWatchKitApp.html), we know that the group assets that this icon belongs is the FlightWatch App group:
 
 ![App Assents](media/App%20Assets_xcassets.png)
 
 Add the icon to the project project's assets:

 [![Add App Asset](media/Add%20App%20Asset.png)](https://youtu.be/VF81Ai9WoSs)
 
## Add Mock Test Data
 
One would expect that data for you app would be obtained from a web service via your iPhone.

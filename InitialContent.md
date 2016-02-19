# Add Content to Project

## Intro
For this section, we will start leveraging the [iWatchDevelopment repository](https://github.com/atsid/iWatchDevelopment) instead of the project you created from scratch in Base Project Setup](BaseProjectSetup). The `'origin/master'` branch will contain an identical project to that which you were instructed to create in that [initial section](BaseProjectSetup).  This section of the tutorial will commence from that *'known'* point. Each 'next' section will have a branch containing  working code developed from previous sections.

This section will setup the basic communication between the iOS app and the iWatch App including the watch's UI layout.  At the end section, what will be presented a static 'look' of the app on the watch.  Dynamic interaction will follow in subsequent sections.
  
## Go!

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
 
## webkit App Storyboard InterfaceController (& some UI layout)

Open Watch\Interface.storyboard, and drag an Interface Controller from the Object Library onto the storyboard canvas. With the interface controller selected, open the Attributes Inspector and set Identifier to Flight and check Is Initial Controller:

[![Add InterfaceController to Storyboard](media/AddInterfaceControllerToWebKitApp.png)](https://youtu.be/APulgl_drIs)

You set the identifier so you can refer to the interface controller in code. Checking Is Initial Controller simply informs WatchKit that this is the interface controller you want to display when the watch app first launches.

*The following 4 steps are demoed in the video that follows the steps...*

1. drag a Group from the Object Library onto the interface controller. 

    > *Although it doesn't look much now, this group will eventually <br>contain the Air ATS logo, flight number, and route.*

1. With the new group selected, head over to the Attributes Inspector and change Insets to Custom. This will reveal four extra text boxes where you can manually set the insets for the top, bottom, left, and right of the group. Change Top to 6 giving the layout group a little extra padding at the top.

1. drag an Image into the group from the Object Library (really, an image holder). Make sure it’s a child of the group, rather than a sibling.

1. use the Image Attributes Inspector, choose the ATS image from the drop down list. Set the image size to a 'fixed' 40x40px:

[![Add ATS Icon to Storyboard](media/AddIconToStoryboardController.png)](https://youtu.be/StATzkh2yB8)

## Layout (the rest...)

Drag another group into the existing group, making sure it appears to the right of the image, and set its Layout to Vertical using the Attributes Inspector. Also change Spacing to 0 and Width to Size to Fit Content. Then drag two labels into the new group, positioning one underneath the other:

> ![Layout0](media/Layout0.png)


Select the upper label and using the Attributes Inspector, set Text to Flight 123 and Text Color to #FA114F.
Then select the lower label and set its Text to MAN to SFO. Your interface controller should now look like the following:

> ![Layout1](media/Layout1.png)

This text is simply placeholder text that’ll be replaced when you hook the interface up to its controller class.
Next, drag another group onto the interface controller, but this time make sure its a sibling of the very first group you added. If you can’t get the group positioned at the correct place in the hierarchy then use the Document Outline instead.

With this new group selected, set its Layout to Vertical and Spacing to 0.
Now, drag three labels into this new group:

> ![Layout2](media/Layout2.png)

Make sure the labels are inside the group, not siblings of the group!
Select the top label and use the Attributes Inspector to change its Text to AA123 Boards.
With the middle label selected, change its Text to 15:06. Also change Text Color to #FA114F, and Font to System, with a style of Regular and a size of 54.0. Finally, change Height to Fixed, with a value of 44.
Select the bottom label and change its Text to On time and Text Color to #04DE71.
Your interface controller should now look like the following:

> ![Layout3](media/Layout3.png)

You’ve now just one more group to add before you can create the outlets and have this interface display some real data.
Drag a new group from the Object Library into the lower group, this time making sure it’s a child rather than a sibling, and that it’s positioned at the very bottom of the containing group. Then add two labels to it. Your complete interface object hierarchy should now look like this:

> ![Layout3](media/LayoutTree.png)

Using the Attributes Inspector, set Text to Gate 1A for the left label. For the right label, set Text to Seat 64A and set the Horizontal alignment to Right.
The completed interface should now look like the following:

> ![Layout3](media/Layout4.png)

## FlightWatch WatchKit Extensions

### Create new FlightInterfaceController

The original Watch ViewController was 'cleaned up' above.  Let's create a new one that is specialized for this app.

Right-click on the Watch Extension group in the Project Navigator and choose `New File…`. In the dialog that appears select `watchOS\Source\WatchKit Class` and click Next. Name the new class `FlightInterfaceController`, and make sure it’s subclassing `WKInterfaceController` and that Language is set to `Swift`.

### Add Static Initialization for all Flight Labels
 
To the default code generated by the creation of the FlightInterfaceController, add  code to provide a static flight to the watch.  Dynamic updating to the watch from the iOS app will be added in future steps:

```
    @IBOutlet var flightLabel: WKInterfaceLabel!
    @IBOutlet var routeLabel: WKInterfaceLabel!
    @IBOutlet var boardingLabel: WKInterfaceLabel!
    @IBOutlet var boardTimeLabel: WKInterfaceLabel!
    @IBOutlet var statusLabel: WKInterfaceLabel!
    @IBOutlet var gateLabel: WKInterfaceLabel!
    @IBOutlet var seatLabel: WKInterfaceLabel!
```

Those IBOutlet's simply outlets for each of the labels you added earlier. You’ll hook them up in just a moment.

Next, add the following property and property observer just below the outlets:

```
    // 1
    var flight: Flight? {
        // 2
        didSet {
            // 3
            if let flight = flight {
                // 4
                flightLabel.setText("Flight \(flight.shortNumber)")
                routeLabel.setText(flight.route)
                boardingLabel.setText("\(flight.number) Boards")
                boardTimeLabel.setText(flight.boardsAt)
                // 5
                if flight.onSchedule {
                    statusLabel.setText("On Time")
                } else {
                    statusLabel.setText("Delayed")
                    statusLabel.setTextColor(UIColor.redColor())
                }
                gateLabel.setText("Gate \(flight.gate)")
                seatLabel.setText("Seat \(flight.seat)")
            }
        }
    }

```
Here’s the play-by-play of what’s happening here:

1. You declare an optional property of type Flight. This class is declared in Flight.swift, which is part of the shared code you added to the Watch Extension target earlier;

1. You add a property observer that is triggered whenever the property is set;
You make sure there’s an actual flight rather than nil in the optional property. You only want to proceed with configuring the labels when you know you have a valid instance of Flight;

1. You configure the labels using the relevant properties of flight;

1. If the flight is delayed then you change the text colour of the label to red.

Now you need to set flight when the controller is first shown. Add the following just below the declaration of flight:

```
override func awakeWithContext(context: AnyObject?) {
  super.awakeWithContext(context)
  
  // Configure interface objects here.
  let formatter = NSDateFormatter()
  formatter.dateFormat = "HH:mm"
        
  let dict = [
    "origin": "ABA",
    "destination": "SFO",
    "number": "AA100",
    "delayed": "no",
    "gate": "1A"
  ];
  flight = Flight(dictionary: dict, formatter: formatter)
}
```

[
![Add FlightInterfaceController](media/AddNewFlightInterfaceController.png)
](https://youtu.be/jypFr178TuA)

### Add Flight.swift Module

Download this [Flight.swift file](code/Flight.swift) to add to FlightWatch WatchKit Extensions Group.

[![Add Flight Module](media/AddFlightModule.png)](https://youtu.be/xrPp5iBxVhA)

## Assign and Relate new FlightInterfaceController to App

### Assign FlightInterfaceController

The new FlightInterfaceController needs to be related to the FlightWatch WatchKit App controller we created in it's storyboard.  Go back to the storyboard, select the layout we created, select the Identity Inspector, and set the Custom Class to `FlightInterfaceController`:
 
![Assign Flight Interface Controller](media/AssignFlightInterfaceController.png)
 
### Relate Labels to FlightInterfaceController fields
 
A series of variables in the FlightInterfaceController were added above with an 'outlet' designation:

```
    @IBOutlet var flightLabel: WKInterfaceLabel!
    @IBOutlet var routeLabel: WKInterfaceLabel!
    ...
    @IBOutlet var seatLabel: WKInterfaceLabel!
```   

It is these 'outlet variables that need to be related to the labels in the outlet.  There are 2 ways to drag-and-drop to create those relationships: 1) from a drop-down context menu on the storyboard controller or, 2) using the ```Assistant Editor``` containing the FlightInterfaceController.swift code.

The next video below will show both drag-and-drop ways, but in the end, the following relationships need to be made:

* ```boardingLabel```: AA123 Boards
* ```boardTimeLabel```: 15:06
* ```flightLabel```: Flight 123
* ```gateLabel```: Gate 1A
* ```routeLabel```: MAN to SFO
* ```seatLabel```: Seat 64A
* ```statusLabel```: On time

[
![Label Controller Relationships](media/LabelControllerRelationships.png)
](https://youtu.be/6D736-JSEl8)

Awesome!  You have a working iWatch App that exposes an initial, static screen for you to view. Let's move onto the next section were the Watch App requests flight data from the iOS App.

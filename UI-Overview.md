# Basic Functionality
This UI framework consists of three types of scripts which are added to uGUI objects. There are "controllers," "views," and then "elements."

### Controllers
Controllers handle navigation / presentation of different views. They are typically placed on the main Canvas in the scene. There is also a special controller for Alerts, than _can_ be placed on a separate canvas, but does not need to be.

### Views
Views handle the display and management of "elements." Typically a single view is active at once, but there are no limitations. There is a special kind of view called an "alert," which is simply a view that takes the entire focus of the screen. The vast majority of UI code should be in classes that inherit from views (or alerts).

### Elements
Elements are the individual UI pieces on the screen; whether it's text, a button, or a dropdown. You can easily create custom elements by inheriting from VisualElement and then overriding it's methods. The most common usage for this is in dynamic lists.

There are a plethora of prefab components included in the UI Framework package. Additionally, if you prefer to generate the base uGUI objects through the Editor you can attach components using the included editor menu. This **will** work for multiple objects at once

Another very important feature is the ability to easily extend this to your custom components. To do that simply inherit from VisualElement (or ListElement if its in a list) and make sure to override `PresentVisuals` where you handling presenting each graphic piece. Additionally, a common setup is to have many conditional pieces that you can handle turning on/off in an override of `SetContext.`
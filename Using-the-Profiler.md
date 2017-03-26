# Virtual Button Box Profiler
The profiler is the program used to edit the virtual button panels and assign keystrokes to buttons. Run the profiler by opening Profiler.exe. You should close the profiler before running the main Virtual Button Box program, otherwise panel position adjustments you make in VR may be lost.

## Using the Profiler
There is no save button in the profiler, all changes are saved immediately when you click a button, press enter in a text box, or switch to a different text box.

The main screen of the profiler looks like this:
![Profiler Main Screen](https://github.com/BManx2000/VirtualButtonBox/blob/master/Documentation%20Images/profiler.png)

### Profile Buttons
![Profile Buttons](https://github.com/BManx2000/VirtualButtonBox/blob/master/Documentation%20Images/profile_buttons.png)

* Profile combo box: Selects a profile from the list of profiles. Type into the combo box to rename the current profile.
* New: Creates a new profile.
* Delete: Deletes the currently selected profile.
* Move Up / Move Down: Moves the currently selected profile up or down in the list. This affects the order the profiles will be shown in the profile selection panel in VR.
* Settings: Shows the global settings screen.
* Profile Settings: Shows the settings screen for the current profile.

### Settings Screen
![Settings Screen](https://github.com/BManx2000/VirtualButtonBox/blob/master/Documentation%20Images/settings.png)

* Laser Mode: Controls whether the laser pointer or the ball pointer will be used. This can also be changed in VR in the profile selection panel.
* Oculus Touch Mode (experimental): This only changes one thing right now. It disables the requirement to click the touchpad to operate switches, instead the switch will be operated when the touchpad axis is greater than 0.5 away from the center. This should work better with the Oculus Touch joystick but I haven't tested it on one.

### Profile Settings Screen
![Profile Settings Screen](https://github.com/BManx2000/VirtualButtonBox/blob/master/Documentation%20Images/profile_settings.png)

* Hide Pointer (DCS): Used to hide the built-in laser or ball pointer when using the DCS world glove model mods. This is explained more on the DCS World wiki page.
* Pointer Alpha: Controls how transparent the laser or ball pointer is. 1 is opaque and 0 is fully transparent.
* Controller Alpha: Controls how transparent the controller position indicator oval is.

### Button Grid Buttons
![Button Grid Buttons](https://github.com/BManx2000/VirtualButtonBox/blob/master/Documentation%20Images/grid_buttons.png)

This is where you add or delete panels to a profile. Controls are the same as adding and deleting profiles.  
IMPORTANT: A maximum of 32 (I think) SteamVR overlays can exist at once. In a profile with more than about 20 panels, you must set the panels to have alpha 0. This will stop the panels from being rendered and they will not take up a SteamVR overlay slot.
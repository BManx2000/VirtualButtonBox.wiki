# DCS World

## Glove Replacement Models
Currently, there is a bug in DCS World when running in the Vive. It renders at a slightly wrong field of view, which causes the SteamVR overlays to not line up exactly with the DCS graphics.

To mitigate this problem, I use the workaround of disabling the built-in pointer, and instead using modified versions of the glove models that appear in DCS when using the Vive controllers.

There are 3 mods included: One for laser mode, one for ball mode, and one that just removes the gloves entirely. Install one of these mods into DCS using JSGME.

Also, any profiles for DCS should have the option "Hide Pointer (DCS)" checked in the profiler.

## Head Position
Virtual Button Box can't tell if you've moved the camera away from the default position in DCS. Therefore, don't use the DCS camera position controls but instead use "Reset Seated Position".

Also, for the A-10C, the default camera position is nonzero and must be reset to zero. Edit "Saved Games\DCS\Config\View\SnapViews.lua", find the "A-10C" line, the find the line "[13] = {--default view" below this. Change the numbers for x_trans, y_trans, and z_trans to 0.

Note: You may need to press numpad 5 in DCS to reset the seated position properly, even though "Reset Seated Position" should do the same thing. I don't know.

## Installing the A-10C Profile
Virtual Button Box comes with a profile for DCS A-10C. To install it, copy the folder named "A-10C" into "Documents\Virtual Button Box". You also need to install the DCS keyboard bindings to "Saved Games\DCS\Config\Input\A-10C\keyboard\Keyboard.diff.lua". If you have any custom keyboard bindings, back them up before doing this and add them back later.
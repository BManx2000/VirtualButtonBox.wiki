# Blender
This guide shows how to use Blender to create precisely positioned button panels for DCS World cockpits. It assumes you already know how to use Blender.

## Importing Cockpit Models
Use this addon to import EDM files into Blender:  
https://github.com/ndevenish/Blender_ioEDM

The cockpit models are found in "Program Files\Eagle Dynamics\DCS World\Mods\aircraft\[aircraft name]\Cockpit\Shape\".

After importing the cockpit into Blender, rotate it 90 degrees around the Blender Z axis to better match the SteamVR coordinate system.

## Measuring Positions
In Blender, press N to show the properties panel. Here you can see the position of the currently selected object or vertex. To find the average position of several objects or vertices, you can select them, press Shift+S, choose "Cursor to Selected", then read the 3D cursor location also in the properties panel.

If no convenient geometry exists for measurement, you may create a plane and position it around the button panel and use this for measurement.

Note: In Blender the Y and Z axes are reversed from what they are in the profiler.

## Measuring Orientation
To find the orientation of a panel, use the following procedure:
1. Create a plane object.
2. Rotate the plane such that it is aligned with the XZ plane in Blender.
3. Press Ctrl+A and choose "Rotation" to reset the plane's orientation.
4. In the properties panel, under "Rotation", choose "YXZ Euler".
5. Rotate the plane object to match the orientation of the panel.
6. In the profiler, for Pitch, enter minus the X angle from Blender. For Yaw, enter minus the Z angle from Blender. For Roll, enter minus the Y value from Blender.

## Creating Reference Images
To create a reference image for use in the profiler, rotate the model so that your desired button panel is parallel to one of the cardinal planes. Press Alt+B to define a clipping region around the panel to exclude unwanted geometry. Align the view to the panel and take a screenshot.

While the panel is aligned to a plane is also a good time to measure the width and height of the panel.
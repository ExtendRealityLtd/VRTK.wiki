This canvas adds a frames per second text element to the headset.
To use the prefab it must be placed into the scene then the headset
camera needs attaching to the canvas:

  * Select `FramesPerSecondCanvas` object from the scene objects
  * Find the `Canvas` component
  * Set the `Render Camera` parameter to `Camera (eye)` which can be
  found in the `[CameraRig]` prefab.

There are a number of parameters that can be set on the Prefab.
Expanding the `FramesPerSecondCanvas` object in the hierarchy view
shows the child `FramesPerSecondText` obejct and clicking on that
reveals additional paramters which can be set via the
`FramesPerSecondViewer` script (which can be found in
`SteamVR_Unity_Toolkit/Scripts/Helper/FramesPerSecondViewer`)
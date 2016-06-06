`[VRTK_HeadsetCollisionFade]`

The purpose of the Headset Collision Fade is to detect when the user's
VR headset collides with another game object and fades the screen to
a solid colour. This is to deal with a player putting their head into
a game object and seeing the inside of the object clipping, which is
an undesired effect.

The reasoning behind this is if the player puts their head where it
shouldn't be, then fading to a colour (e.g. black) will make the
player realise they've done something wrong and they'll probably
naturally step backwards.

If the headset is colliding then the teleport action is also disabled
to prevent cheating by clipping through walls.

If using `Unity 5.3` or older then the Headset Collision Fade 
script is attached to the `Camera (head)` object within the 
`[CameraRig]` prefab.

If using `Unity 5.4` or newer then the Headset Collision Fade 
script is attached to the `Camera (eye)` object within the 
`[CameraRig]->Camera (head)` prefab.

The following script parameters are available:

  * **Blink Transition Speed:** The fade blink speed on collision.
  * **Fade Color:** The colour to fade the headset to on collision.

The following events are emitted:

  * **HeadsetCollisionDetect:** Emitted when the user's headset
  collides with another game object.
  * **HeadsetCollisionEnded:** Emitted when the user's headset
  stops colliding with a game object.

The event payload that is emitted contains:

  * **collider:** The Collider of the game object the headset has
  collided with.
  * **currentTransform:** The current Transform of the object that
  the Headset Collision Fade script is attached to (Camera).

An example of the `VRTK_HeadsetCollisionFade` script can be
viewed in the scene `SteamVR_Unity_Toolkit/Examples/011_Camera_HeadSetCollisionFading`.
The scene has collidable walls around the play area and if the player
puts their head into any of the walls then the headset will fade to
black.
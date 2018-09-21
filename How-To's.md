This page will contain documentation about how to implement various UI components.

# Controllers

Looks like the best way to implement movement controls with the Vive is to use the SteamVR plugin from the asset store. There's quite a few tutorials online, but here's a short [video tutorial](https://www.youtube.com/watch?v=EUnQ4whsQcU) and a nice [written tutorial](https://www.raywenderlich.com/792-htc-vive-tutorial-for-unity) that should be useful.

The video tutorial also provides a way to restrict vertical movement.

Scripts that control movement:
* VRTouchpadMove.cs: Controls left controller trackpad movement. 
* VRTouchpadRotate.cs: Controls right controller trackpad rotation. 
* ControllerGrabObject.cs: Enables controller to grab and move objects.
This page will contain documentation about how to implement various UI components. All scripts are located in (Assets > Scripts).


# Controllers

The controls and scripts were made to work with the HTC Vive. The [SteamVR Plugin](https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647) from the Unity asset store must be installed to use the controllers.

Remove any existing camera object and add the Camera Rig prefab to the Heirarchy (Assets > SteamVR > Prefabs > [Camera Rig]).

The Following scrips must be added as components to the left and/or right controllers.

Scripts that control movement:
* VRTouchpadMove.cs: Controls left controller trackpad movement. 
* VRTouchpadRotate.cs: Controls right controller trackpad rotation. 
* ControllerGrabObject.cs: Enables controllers to grab and move objects with trigger.
* VRControllerFloat.cs: Enables controllers to float up or down with grip button. Must change direction variable to control direction.

# Pathfinder

In order to use the pathfinder in a scene, the scene must have a NavMesh built for it. The NavMesh defines the walkable areas of the scene. [How to build a NavMesh](https://docs.unity3d.com/Manual/nav-BuildingNavMesh.html).

The pathfinding script calculates a [NavMeshPath](https://docs.unity3d.com/ScriptReference/AI.NavMeshPath.html) and uses a    [LineRenderer](https://docs.unity3d.com/ScriptReference/LineRenderer.html) to draw the path between two objects.

To create a line from an object to the user using the HTC Vive + SteamVR set up, the following script must be attached to object you wish to draw a line to. The target variable must then be set to [Camera (head)]. Ultimately any gameObject can be a target.  

Scripts that define Pathfinder
* LineAgent.cs: Creates a path from a GameObject to a target GameObject. 


# Teleport Pad (change scenes)

In order to teleport to different scenes, the scenes must first be present in the build settings for the project.
Here is some information regarding the build settings and how to add scenes to the project.
* [Build Settings](https://docs.unity3d.com/Manual/BuildSettings.html)

The teleport script can be dropped onto an object like any other component.  It takes the name of the scene as the target scene to teleport to. The script uses colliders to detect if the scene should change.  If the collider around the user enters the collider of the object that possesses the teleport component, the scene will change to the desired scene specified by name.  This means some kind of collider needs to be implemented around the user.  Also, the [CameraRig] gameObject is transferred over to the new scene.  Make sure the default camera in the destination scene is deleted to avoid unexpected behavior from the [CameraRig]. 

Scripts
* Teleport.cs
  

# Menu

The SteamVR_TrackedController.cs script from the SteamVR plugin and our custom SteamVR_LaserPointer.cs script must be added to one of the controllers. The MenuHandler.cs can be added to any object - Passing in the relevant menu and controller to the component. The FollowTarget.cs script can be added to an object to make it follow both the position and rotation of another object. Our MenuSystem prefab gives an example of how to make a head tracking menu system that interacts with the laser pointers.  It is recommended to make the MenuSystem a child of the [CameraRig] gameObject especially if teleporting to a new scene is required, else a new instance of the MenuSystem must be added to each individual scene that needs it. 

Scripts:
* SteamVR_LaserPointer.cs
* MenuHandler.cs
* FollowTarget.cs
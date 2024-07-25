# Mandatory Trackers
There are two trackers that must be present in an experimental scene in order to collect valid data for playback:

* PBCameraTracker - A tracker designed for the camera that renders the perspective seen by a participant. This becomes the default perspective that's shown during Playback. For recording additional perspectives on experimental Trials, refer to the section on Playback Cameras.
* PBGlobalTracker - Stores global state information and allows playback to be configured to the specific needs of the scene. Details on how to include this are in the next section.

# Experimental Scene Setup
Once you've finished scripting any necessary UPBSTrackers, it's time to start readying your scene for UPBS integration. The first step is to apply UPBSTrackers for all stimuli you wish to record, just like UXF. However, every step between adding Trackers and collecting data are new to UPBS.

UPBS comes with two prefabs that are core to setting up an experimental scene, located at Assets/UPBS.Package/UPBS Main/Prefabs/Runtime.
1. Global Manager - This contains the Global Tracker and some components that provide it necessary information. Use the PBGlobalFrameRate component to modify the experiment's default target frame rate.
2. Playback Tracker Manager - This object handles the initialization of all UPBSTrackers in the scene by assigning and recording a unique PBTrackerID value.

---

**PBTrackerID's (AKA TID)**
These are unique identifiers for Trackers that link together Trackers, the data they produce, and Reflections that are generated. These components are automatically attached to every UPBSTracker and PBReflection instance and their value can be found in output file names. TID's are randomly generated using a user-provided seed during playback scene setup and are serialized unlike Unity's InstanceID's.

For dynamically instantiated tracked GameObjects, PBTrackerID's also store data on a GameObject's position within its prefab hierarchy. 

---

These two should be added to your experimental scene as independed, root GameObjects.


Data Recording Output
UPBS maintains the UXF data output format, but adds directories that sort tracked data.

UPBS also adds a "tracker info" file. This is .json formatted metadata on each tracker to facilitate Playback.

# Playback Scene Generation
Playback scenes are created using a `PlaybackSceneGenerator` object, this is a `ScriptableOjbect` meaning you can define different generators to be used across various scenes.

To get started, a scene generator can be created by right-clicking in the Asset window, and navigating to `Create > UPBS > Playback Scene Generator`. 
The core of scene generator configuration is defining which Component types get preserved during scene replication. Generally, a good rule to follow is any component that creates an experiment's visual stimulus should be preserved. The scene generator is forced to include PBTrackers and includes by default things like meshes and lights which will are desirable preservation targets wherever they're present. Beyond those basics, it's up to the user to make additions to that list.

An additional field has been added for any Prefabs that should be instantiated within the scene after replication is complete. By default, this field is populated by Prefabs essential for making Playback work, so don't remove these!
The last noteworthy field is the scene suffix. The string provided here will be applied to the end of the generated scene name. Use this to help keep track of the scenes you generate.


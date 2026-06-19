# Intro
Scripting behavior for Playback Trackers (i.e. members of the `UPBSTracker` class) can be one of the more technical and time intensive parts of UPBS setup. For experiments performing any simple changes in visual stimulus, a series of common use-case `UPBSTracker` types have been created:
* PBPositionRotationTracker
* PBScaleTracker
* PBColorTracker
* PBCameraTracker (mandatory)
* PBSkinnedMeshTracker

---

**Note:**
These pre-existing trackers can be freely edited to better suit an experiment's needs. For example, field of view data can be scripted into the PBCameraTracker by adding code for an additional row of data. However, removing data or code from these classes may break the provided examples.

---
# UPBSTracker Creation

1. Create a new C# script that inherits from `UPBSTracker` (not UXF's Tracker class)
2. Create two more C# scripts that we'll populate later. Name them in way that logically relates them to the `UPBSTracker` you just created

	* A script inheriting `PBFrameData`

	* A script inheriting `PBReflection`
	
Note: Visual studio's intellisense will generate text unimplemented functions. We'll be going over each individually, but this can be handy for saving time here

3. override `FrameDataType` and have it return an instance of the FrameData you just created
4. Override `ReflectionType` and have it return it the Type of the reflection you just created
5. Override the `MeasurementDescriptor` getter to return the base descriptor with a code for this tracker type appended to the end.

	* You're free to define this code anywhere. Default trackers define their code in the UPBS `Constatnts.cs`
6. Override the UXFDType getter. If you wish for an instance of this tracker to be mandatory, return the PBMandatory enum value. Otherwise, use AdditionalTrackers
7. Override `GetCurrentValues()` and implement the same way you would for UXF

```csharp
        protected override UXFDataRow GetCurrentValues()
        {
            var row = base.GetCurrentValues();
            row.AddRange
                (
                new List<(string, object)>()
                {
                    ("WorldPosition_x", transform.position.x),
                    ("WorldPosition_y", transform.position.y),
                    ("WorldPosition_z", transform.position.z),

                    ("EulerRotation_x", transform.eulerAngles.x),
                    ("EulerRotation_y", transform.eulerAngles.y),
                    ("EulerRotation_z", transform.eulerAngles.z)
                }
                );
            return row;
        }
```

# PBFrameData Creation
Now that our Tracker is ready, we can begin defining how our data will be parsed and stored. Each instance of a FrameDataClass represents a single row of data. These are ultimately created and stored by the PBFrameLibrary, which creates 1 instance for every row in every tracker. Reflections and Visualizations can use the library as a lookup system to pull copies of your data as needed.

1. Declare the variables that your tracker data will be parsed into.

	a. You are free to assemble the data into any data structure as desired. For a more complex example, refer to `PBSkinnedMeshFrameData.cs`

	b. Generally, you want to use the same data structures you retrieved row data from in. i.e. if you recorded position and rotation from two Vector3's, the variables defined in your FrameData will be a Vector3 for position and a Vector3 for rotation.

2. Make sure your FrameData class implements a default constructor, even if that constructor is empty
3. Implement a copy constructor for easy dupliction
4. Override `ParseRowInternal()` - This function defines how the csv data gets placed into the variables you defined in step 1.

	a. The PBFrameParser that gets passed in is a pre-existing utility that allows you to associate row data with column names, and perform easy parsing

5. Override `GetClassHeader()` - This returns a string array of every column in your class' data. Some helper functions are included to make the process of declaring headers more consistent and less tedious. Using base values in your result is essential and the order is important.

# PBReflection Creation
These scripts determine how FrameData is used to produce visual results during Playback's runtime. Reflections are automatically added to gameobjects in the heiarchy in place of trackers. Where there was once a tracker, there was now a reflection. This means that in most cases, Reflection code can be implemented on the same GameObject it's attached to.
1. Override `Refresh()` - Fetch the FrameData from the (automatically) targeted UPBSTracker, and do something with it
2. That's all :)

# Dynamically Spawned Trackers
In some environments, it may be desirable to have tracked gameobjects that are Spawned at runtime. Playback scene generation copies only the gameobjects currently present in the experimental scene, which means that instantiated objects require a bit more work.
1. Ensure that the Playback Scene Generator used for the prefab's host scene is set as the default generator. More about scene generators can be found [here](https://github.com/xmarshall39/unity-playback-suite/wiki/Scene-Setup-&-Playback-Generation#playback-scene-generation).
2. Create a prefab of your tracked object with any UPBSTracker's added in its prefab hierarchy. 
3. One the object has been created and configured, right click on the prefab asset in the Project tab. Click `Create > UPBS > Create Reflection Prefab`. This creates a new prefab using the generator's replication process that will be spawned during playback.
4. When implementing tracked object instantiation in code, use the `InitializeDynamicallySpawnedTracker()` function immediately after. This will setup all necessary Playback metadata for that object's instance.

```csharp
     private void Start()
     {
         GameObject bullet = Instantiate(bulletPrefab, spawnPoint, transform.rotation, transform);
         if (bullet.TryGetComponent(out UPBS.Data.UPBSTracker tracker))
         {
             tracker.InitializeDynamicallySpawnedTracker(true, bullet.GetInstanceID());
         }
     }
```

Now, when running the target scene in Playback, reflection prefabs will be automatically applied when the scene is loaded using Addressables.
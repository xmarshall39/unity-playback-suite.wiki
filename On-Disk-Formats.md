At runtime, UPBS follows the UXF experimental structure of Participants, Session, Blocks, and Trials by default. Understanding how UXF defines these terms is useful and more information can be found on their wiki. However, UPBS is really only considered with Trials and treats them (and their output) as discreet replay modules. This is why, when loading a playback scene, users are expected to select a Trial folder first. Below is the directory structure of the Trial folder as output UPBS

Subfolders are organized as follows:
Mandatory - Contains any trackers/metadata required for playback to function. A trial containing only this folder should load without error.
Additional - Contains all other tracked data in an experiment
External - Location for the user to put any data collected without UXF/Unity during experimental runtime. Typically, any data collected by a 3rd party device goes here
PostProcess - This folder is created during playback and used to contain any output created by UPBS Post Process Pipelines

Mandatory and Additional folders contain the data collected at experimental runtime and follow a consistent format. Each tracked object produces a .csv and .json file. The .csv file resembles the UXF tracker file, but contains additional data rows. The tracker.json file is a collection of metadata.
Tracker.csv
The tracker.csv file resembles the UXF tracker file, but contains additional data rows. The UPBS tracker.csv adds the following data headers:
Timestamp - A unix timestamp essential for synchronizing UPBS correctly
IsActive - The active state of a tracked object when a given frame of data is collected. Disabled tracked objects won’t be rendered during playback

Tracker.json
This a complex collection of tracker metadata essential for playback. It includes the following information:
| Command | Description | Default Value |
|--- | --- | --- |
| TID | Unique identifier for the tracker | 0 |
| prefabHierarchyKey | If this tracked object is spawned from a prefab, this denotes its position in the prefab hierarchy | -1 |
| prefabInstanceID | Like a TID, but for Trackers spawned at runtime | 0 |
| recordingRate | The interval between frame rows in ms | 0 |
| frameDataAssemblyName | Reflection information used to create and initialize reflections in the playback scene | “” |
| dynamicallyCreated | Was this tracker spawned at runtime? | false |
| assetAddress | Asset of dynamically spawned object if using asset bundles | “” |
| replicationPrefabAssetPath | I forgot | “” |
| firstTimestamp | The first timestamp data was collected for this tracked object | 0 |
| lastTimestamp | The last timestamp data was collected for this tracked object | 0 |
| initialTransformRecord | An array of transforms for a tracked object and all of its children. If initial transform information is set via script only once at the beginning of the trial, this can be useful | [] |

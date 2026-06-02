While UPBS relies on UXF for its data collection, however some users may opt to utilize custom data collection pipelines. This section outlines how to structure data in a playback-compatible format.
Trials:
A minimal expectation of UPBS is that individual experimental trials produce distinct output files for each tracked object and its metadata. Trials should be functionally self-contained and its recommended that you follow the file output structure used by UPBS

. 
└── Participant/
 └── Session/
 └── Trial/
 ├── Mandatory/
 │ ├── global.csv
 │ ├── camera.csv
 │ ├── global_meta.json
 │ └── camera_meta.json
 └── Additional/ 
├── additional_1.csv
 └── additional_1.json 

When loading data into UPBS, any Trial folder can be selected and within it is all information needed to initialize playback. Here, I’ll describe the contents of the Trial folder. A Trial folder will be created with two immediate child folders. The Mandatory subfolder will contain the bare minimum data necessary for playback to function and are byproducts of the two necessary Trackers mentioned earlier in the setup guide. First is the Global Tracker which creates global.csv and global.json.
# Post Process Pipeline
The UPBS Post Process Pipeline describes a set of features used to import data collected by 3rd party software into and export new data from Playback Mode. Any .csv file setup with a UPBS timestamp can be integrated in the Playback scene so long there is a FrameData class to parse it.
## Setting Up External Data for UPBS Import
Let's say we a program set to record the real-world posing information of a subject during trials that creates one .csv of data per Trial. If we want Playback to have access to the subject's recorded pose on every frame, we'd have to do as follows:
- Use the provided Timestamp conversion tool to add UPBS timestamps to our external data
- Create a .json metadata file for the data. This file should share the same name as its corresponding .csv data file. It should have the following fields in common with tracker metadata files:
```
{
  "dataFileName": "",
  "frameDataAssemblyName": "",
  "firstTimestamp": -1,
  "lastTimestamp": -1
}
```
More information on these fields can be found in the [On Disk Formats](https://github.com/xmarshall39/unity-playback-system/wiki/On-Disk-Formats) page.
- Create a FrameData class for parsing the desired rows in your data file
- Now, when loading the trial, external data rows can be accessed from the `PBFrameDataLibrary`
## Timestamp Conversion
It's expected that most devices won't share the same timestamp format as UPBS, so we've provided a simple python script that can be used to add a UPBS Timestamp datatable column to other .csv datasets. To use it, you need the following:
- A .csv file of externally collected data
- The name of the timestamp column from that external data
- A UPBS Timestamp representative of when that data was collected
With that information, you can run `timestamp_converter.py` as follows:
```
python timestamp_converter.py [EXTERNAL_CSV_PATH] [TIMESTAMP_COL_NAME] [UPBS_STARTING_TIMESTAMP]
```
When imported into Unity, the default approach to resolving different external data with higher sampling rates than the original playback data is to use a zero-order hold approach. However, users have full control over what frames are used in playback through their implementation of [PBReflection components] (https://github.com/xmarshall39/unity-playback-system/wiki/Playback-Tracker-Scripting#pbreflection-creation) .

## Playback Image Rendering
From the Playback Settings Menu, users can trigger a process that captures each frame of Playback as a .png image from the perspective of any configured cameras. The main Playback camera is setup by default. This Image Rendering process steps through every frame and renders the camera's view to a texture sorted within the Trial's `Post Process/ImageRendering` folder.
### Setup
- Configure the ImageRendering Process in the settings menu
- To add camera perspectives to image rendering other than the main, attach a `PBRenderCamera` component to a GameObject with a Camera

## Converting Playback Frames to Video
In order to convert your exported Playback frames into a video, you can use the following FFMPEG command when your root directory is within the images folder:
```
ffmpeg -f concat -safe 0 -i concat-demuxer.txt -fps_mode vfr -pix_fmt yuv420p output.mp4
```
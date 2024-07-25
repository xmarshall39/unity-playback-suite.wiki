# Playback Initialization Scene
This scene is the entry point of Playback located at the root UPBS folder. It's a simple interface that allows you to select any valid folder of Trial data and load it into any corresponding playback scene. The Global Tracker contains information on the original data collection scene, and uses that to find all of its Playback variants. If the provided Trial Data folder is valid, those scenes will appear in a drop down below the path name. Select your desired Playback scene and click “Load Scene”

# Main Playback UI
Playback's primary interface appears after scene loading finishes and functions much like a standard video player, allowing the user to play pause, rewind, and modify playback speed.

Playback speed is determined by the original target frame rate of your experiment, and will default to that speed. Adjusting the speed slider will therefore modulate speed relative to that base frame rate. However, maximum Playback speed may be limited by your machine when processing expensive environments and Refresh() calls.

# Image Rendering
Pressing the R key while the Playback UI is active will kickoff the Image Rendering process. UPBS will take control of the currently active camera and disable the Playback UI. Then, it'll walk through each frame and render that camera's perspective to an image. Images are saved to the loaded Trial's directory. 

# Settings Menu & Scripting
TODO

# Playback Cameras
TODO
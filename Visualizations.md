# Visualizations
Visualizations are aspects of the Playback Scene that are extrapolated from the collected data. They are designed to refresh on every change to Playback's state, which allows for additional visual elements to be rendered alongside the base scene. Visualizations can be included in the image rendering process.

# Alternative Cameras
Alternate camera perspectives can be added to Playback scene by placing a `PBSceneCamera` component in the scene and adding to the the `PBCameraManager`. You can also add a `PBRenderCamera` component to hook this camera to the image rendering process.

TODO

# Importing External Data

## Timestamp Conversion
- Document timestamp converter

# Converting Playback Frames to Video
Playback Image Rendering:
- Outputs PNGs of each frame to a folder
- 
ffmpeg -f concat -safe 0 -i concat-demuxer.txt -fps_mode vfr -pix_fmt yuv420p output.mp4
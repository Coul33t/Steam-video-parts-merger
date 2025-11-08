# Recover videos from Steam in-game recording
## Pre-requisites
* Having recorded the session (of course)
* ffmpeg (for merging video and audio)
  
## Where are the files?
Somewhere into `C:\Program Files (x86)\Steam\userdata\[a number]\gamerecordings`

## How to transform them into a video?
Concatenate video files:
`cat init-stream0.m4s chunk-stream0-*.m4s > video.mp4`

Concatenate audio file:
`cat init-stream1.m4s chunk-stream1-*.m4s > audio.mp4`

Merge both of them:
`ffmpeg -i video.mp4 -i audio.mp4 -c copy output_video.mkv`

Convert to any other format if you wish. Note that you *should* first merge them into .mkv format, in order to be sure that there won't be any desync between video and audio. I haven't tried directly creating an .mp4 file.

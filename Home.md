Welcome to the ffmpeg_hints wiki!

ffmpeg -i in.mp4 -c:a copy -filter:v "crop=1920:1080:250:0" out.mp4 - crop down to 1920:1080, offset 250:0

-filter:v "color=red@0.2:1920x1080 [c]; [in][c] overlay=250:0" - draw opaque overlay box

-filter:v "drawbox=x=250:y=0:w=1920:h=1080:color=red@0.5" - draw red box


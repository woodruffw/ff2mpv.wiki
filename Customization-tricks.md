# How to just play audio in mpv with GUI

Some times you just want to listen to the audio of a video and conveniently there `--no-video` flag on your ff2mpv.py saving some bandwidth and other resources. But  (if using the addon function) there is no way to control the volume and other properties of the video, this can be solved with **`--force-windows=yes` flag** to display the mpv client. In your **ff2mpv.py**:
```
args = ["mpv", "--force-windows=yes", "--no-video", url]
```
## The mpv's Argument --profile
These flags can be put in a profile too in your **mpv.conf** (as all your flags can). The appended lines would look like this:
```
[music]
no-video
force-windows=yes
```
> The name "music" can be "potato" if you want, this is just a variable.

Then in your **ffmpv.py**:
```
args = ["mpv", "--profile=music", url]
```
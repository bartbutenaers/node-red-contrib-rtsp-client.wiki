You could install FFmpeg very easily via the APT (Advanced Packaging Tool):
```
sudo apt update
sudo apt install -y ffmpeg
```
However in this case FFmpeg will be downloaded from the [Debian repository](https://wiki.debian.org/DebianRepository), and that will be an older version of FFmpeg.  

However on my Raspberry Pi 4 that older FFmpeg version was not sufficient, because the RTSP node failed due to this error:
```
Option not found
```
The problem appeared to be the *"stats_period"*, which is an FFmpeg command argument which the RTSP node needs.  But the older FFmpeg version did not support this feature yet.

Therefore I decided to install my own FFmpeg from scratch, because then I could download the latest version.  I have hesitated a bit before I get started, because I had a lot of build problems in the past in similar situations...

However it went very smooth, and was completed in a rather short amount of time.  To do that all credits go to the author of this [tutorial](https://jollejolles.github.io/pirecorder/other/install-ffmpeg-raspberry-pi.html).  

Remarks about the above tutorial:
* The free H.264 decoder (from VLC) will also be installed, which is normally not available in the standard FFmpeg builds (due to license issues).
* The ``--enable-omx` and `--enable-omx-rpi` parameters have been used to include ***hardware acceleration*** of the H.264 codec on the GPU of the Raspberry.  You can select that decoder (if you ever should need it) here:

   ![image](https://user-images.githubusercontent.com/14224149/173793634-475cc1d6-3ed3-413a-bcde-b05b432df8af.png)

   By executing the H.264 encoding/decoding on the GPU, the CPU will be much less loaded.  Note that the GPU does not do anything for the JPEG images (which can also be outputted by this node).  All JPEG processing (e.g. rescale resolution, and so on...) will still need to be calculated by the CPU.
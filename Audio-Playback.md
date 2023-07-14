Play .wav audio files using `cmd aplay \<path-to-file\> \<vol\>` command.  

Supported .wav files may be generated using ffmpeg as well:
 
```
 ffmpeg -i in.wav -acodec pcm_s16le -ac 1 -ar 16000 out.wav
 ```
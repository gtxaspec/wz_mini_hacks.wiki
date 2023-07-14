You may use the `cmd aplay` command to play audio through the device speaker.

### Audio Files

Play .wav audio files using `cmd aplay \<path-to-file\> \<vol\>` command.  

Supported .wav files may be generated using ffmpeg as well:
 
```
 ffmpeg -i in.wav -acodec pcm_s16le -ac 1 -ar 16000 out.wav
 ```

### Streaming Audio

You can play streaming audio from an online radio station by running the following commands:

`mkfifo /opt/wz_mini/tmp/stream`

v2 cam:
`ffmpeg -nostdin -f mp3 -i <stream url> -c:a pcm_s16le -f s16le -ac 1 -ar 8000 pipe:1 > /opt/wz_mini/tmp/stream 2> /dev/null &`

v3 cam:
`ffmpeg  -nostdin -f mp3 -i <stream url> -c:a pcm_s16le -f s16le -ac 1 -ar 16000 pipe:1 > /opt/wz_mini/tmp/stream 2> /dev/null &`

`cmd aplay /opt/wz_mini/tmp/stream 30 2> /dev/null &`

To stop playback:

```
pkill ffmpeg
rm -f /opt/wz_mini/tmp/stream
```
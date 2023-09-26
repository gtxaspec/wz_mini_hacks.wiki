# go2rtc
Full documentation:[https://github.com/AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc)

go2rtc supports RTSP, WebRTC, HomeKit, FFmpeg, RTMP, and more! See [[Streaming Configuration|Configuration-File#go2rtc-streaming-server]] for wz_mini specific configuration information. 

#### Quick go2rtc RTSP Info:

Access the UI via http://<ip_address>:1984/

![image](https://github.com/gtxaspec/wz_mini_hacks/assets/12115272/4c30c52c-6a23-45cb-be21-a5d498299f63)

Click "links" to see the endpoint addresses for RTSP clients:

![image](https://github.com/gtxaspec/wz_mini_hacks/assets/12115272/644c4d72-620c-4477-a990-4df4d6101bf2)

# v4l2rtspserver (deprecated)

stream | endpoint | url
-- | -- | --
single| video1 | rtsp://login:password@IP_ADDRESS:8554/unicast
multiple | video1,video2 | rtsp://login:password@IP_ADDRESS:8554/video1_unicast AND rtsp://login:password@IP_ADDRESS:8554/video2_unicast
multiple | video6,video7 | rtsp://login:password@IP_ADDRESS:8554/video6_unicast AND rtsp://login:password@IP_ADDRESS:8554/video7_unicast

# V4L2 Device Endpoints

Camera | 1080p Endpoint | 360p Endpoint
-- | -- | --
Wyze Cam V2 | /dev/video6 | /dev/video7
Wyze Cam V3 | /dev/video1 | /dev/video2
Wyze Cam Floodlight | /dev/video1 | /dev/video2
Wyze Cam Pan | /dev/video6 | /dev/video7
Wyze Cam Pan v2 | /dev/video1 | /dev/video2
Doorbell Camera | /dev/video1 | /dev/video2

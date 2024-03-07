Stream Assist integration is used to receive the RTSP stream from the Android device to do wake word detection.  Stream Assist depends on a Home Assistant Assist being configured.  

Project repo:  https://github.com/AlexxIT/StreamAssist

The best way to set up everything for Stream Assist is to follow this excellent guide by fixtSE.  Note that the application he shows should be replaced with Web IPCam as mentioned previously.  The configuration option for 'Stream URL (RTSP/RTMP/HTTP) should be  ```rtsp://192.168.0.152:8080/h264_ulaw.sdp```  be sure to change the example IP to match the IP of your Android device 


**Video instruction from fixtSE**

[![Local Voice Assistant: Using your Cameras & Speakers in HA](https://img.youtube.com/vi/fP_BNFWLYnk/mqdefault.jpg)](https://www.youtube.com/watch?v=fP_BNFWLYnk)

 rtsp://192.168.0.247:8080/h264_pcm.sdp and with rtsp://192.168.0.247:8080/h264_ulaw.sdp


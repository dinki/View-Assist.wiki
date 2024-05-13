Stream Assist integration is used to receive the RTSP stream from the Android device to do wake word detection.  Stream Assist depends on a Home Assistant Assist being configured.  

Project repo:  
https://github.com/AlexxIT/StreamAssist

Install Home Assistant Community Store (HACS):

https://github.com/dinki/View-Assist/wiki/Install-Home-Assistant-Community-Store-(HACS)

# Installation and configuration

The best way to set up everything for Stream Assist is to follow this excellent guide by fixtSE.  The guide can be mostly followed with the following excpetions:
* The application he shows should be replaced with Web IPCam as mentioned previously.  
* The configuration option for 'Stream URL (RTSP/RTMP/HTTP) should be  ```rtsp://192.168.0.152:8080/h264_ulaw.sdp```  if using IP Webcam app.  Use ```rtp://192.168.0.152:55555``` if using RtpMic app.  Be sure to change the example IP to match the IP of your Android device 
* The media player device should be set to the device you'd like the audio to play from.  I am using the media player device exposed from Fully Kiosk (eg media_player.tabletfullkiosk )

**Video instruction from fixtSE**

[![Local Voice Assistant: Using your Cameras & Speakers in HA](https://img.youtube.com/vi/fP_BNFWLYnk/mqdefault.jpg)](https://www.youtube.com/watch?v=fP_BNFWLYnk)

Additional installation and configuration can be found here:
https://github.com/AlexxIT/StreamAssist?tab=readme-ov-file#installation

--------
<img src="https://github.com/dinki/View-Assist/assets/2521542/f8355663-1653-41bc-ac25-61f806e9c479" width="60%">


Also, be mindful that the mic switch is on.  I have seen this turn off when rebooting the Android device and need to write an automation to ensure it is always on on boot.
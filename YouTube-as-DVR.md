# Direct streaming to YouTube

YouTube offers not only LiveStreming but also can record this stream.

Up to 12 hours of LiveStream can be recorded. 

Direct streaming to YouTube is possible but not currently supported by OpenIPC.

### Direct streaming can be done with MiniHttp

Direct streaming to YouTube could be done with the help of RTMP but there are currently no plans add this protocol to the main streamer MiniHttp.

### Direct streaming can be done with FFMPEG

There are two modes available: "old one", H264 over RTMP an a "new one", H265 over HLS. 

Both methods were not tested in production and still in development mode. See following links for details:

[H264 over RTMP](https://gist.github.com/widgetii/43188b185f2c2180b994e89c74741fe2)

[H265 over HLS](https://gist.github.com/widgetii/ec275524dd621cd55774c952bee4c622)

Some build instructions:

https://github.com/ZigFisher/Glutinium/blob/master/hi35xx-ffmpeg/0_Build.sh
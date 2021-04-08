# Integration examples with Digital Video Recording systems

## Trivial stream recording

Below are some examples how to record video streams with various utilities.

#### gstreamer

* rtsp h264 stream:

`gst-launch-1.0 rtspsrc location=rtsp://192.168.1.10:554/stream=0 ! rtpjitterbuffer ! rtph264depay ! h264parse ! mp4mux ! filesink location=stream0_h264.mp4 -e`

* rtsp h265 stream:

`gst-launch-1.0 rtspsrc location=rtsp://192.168.1.10:554/stream=0 ! rtpjitterbuffer ! rtph265depay ! h265parse ! mp4mux ! filesink location=stream0_h265.mp4 -e`

#### ffmpeg

#### vlc


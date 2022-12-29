# Linux
It seems like every single software is happy to accept the GB Interceptor. Of course, glitches can be expected in some cases when the software did not expect a 160x144 resolution.

|Software|Status|
|--------|------|
|ffmpeg|:heavy_check_mark:|
|OBS|:heavy_check_mark:|
|VLC|:heavy_check_mark: (You might want to reduce VLC's default 300ms buffer to reduce latency.)|
|Zoom|:heavy_check_mark:|

# Windows

|Software|Status|
|--------|------|
|OBS|:heavy_check_mark:|
|VLC|:x: Seems to have trouble with the format and throws an error.|
|Zoom|:heavy_check_mark: (Note that Zoom tends to hang if the Interceptor does not react properly. Unplugging and reconnecting can help.)|

# MacOS
USB video class devices are supported and the Interceptor is recognized, but I could not get it to work with any software. I suspect that the USB video class driver is not happy with the exotic combination of video parameters, but this should be worth further investigation.

Also see [#1](https://github.com/Staacks/gbinterceptor/issues/1)

# Android
USB video class devices are supported when the Android device supports USB OTG (pretty much all devices with USB-C). However, few apps support the video format of the GB Interceptor.

|Software|Status|
|--------|------|
|USB Camera (com.shenyaocn.android.usbcamera)|:heavy_check_mark:|
|USB Camera Viewer (com.homesoft.usb.camera)|:x: Reports that the format is not supported.|
|USB OTG camera, Endoscope app (net.usb.usby)|:x: No image|

# iOS
There is no general support for the USB video class on iOS. Maybe Apple will add this in the future...
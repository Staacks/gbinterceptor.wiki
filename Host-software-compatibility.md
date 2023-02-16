# Linux
It seems like every single software is happy to accept the GB Interceptor. Of course, glitches can be expected in some cases when the software did not expect a 160x144 resolution.

|Software|Status|Note|
|--------|:------:|-----|
|ffmpeg|:heavy_check_mark:||
|OBS|:heavy_check_mark:||
|VLC|:heavy_check_mark:| You might want to reduce VLC's default 300ms buffer to reduce latency.|
|Zoom|:heavy_check_mark:||

# Windows

|Software|Status|Note|
|--------|:------:|-----|
|OBS|:heavy_check_mark:||
|VLC|:x:| Seems to have trouble with the format and throws an error.|
|Windows Camera|:heavy_check_mark:| Interceptor needs at least firmware 1.0.3|
|Zoom|:heavy_check_mark:| Note that Zoom tends to hang if the Interceptor does not react properly. Unplugging and reconnecting can help.|

# MacOS

|Software|Status|Note|
|--------|:------:|-----|
|Face Time|:heavy_check_mark::warning:| See remark below|
|OBS|:heavy_check_mark::warning:| See remark below|
|Photo Booth|:heavy_check_mark::warning:| See remark below|
|VLC|:heavy_check_mark::warning:| See remark below|

Works on MacOS since Interceptor firmware 1.0.1. This has been successfully tested on a MacBook Pro with Intel CPU and Ventura 13.1. Unfortunately, the **image is distorted and green on an M2 Macbook Air** and I suspect that it is a bug in the driver for Apple CPUs, probably related to the Interceptors NV12 color format as other cameras work. Also see [#1](https://github.com/Staacks/gbinterceptor/issues/1)

# Android
USB video class devices are supported when the Android device supports USB OTG (pretty much all devices with USB-C). However, few apps support the video format of the GB Interceptor.

|Software|Status|Note|
|--------|:------:|-----|
|USB Camera (com.shenyaocn.android.usbcamera)|:heavy_check_mark:| Note that this app hangs in version 1.0.1 and 1.0.2 of the Interceptor firmware. Fixed in version 1.0.3|
|USB Camera Viewer (com.homesoft.usb.camera)|:x:| Reports that the format is not supported.|
|USB OTG camera, Endoscope app (net.usb.usby)|:x:| No image|

# iOS
There is no general support for the USB video class on iOS. Maybe Apple will add this in the future...
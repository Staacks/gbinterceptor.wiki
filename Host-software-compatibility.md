# Linux
It seems like every single software is happy to accept the GB Interceptor. Of course, glitches can be expected in some cases when the software did not expect a 160x144 resolution.

|Software|Status|Note|
|--------|:------:|-----|
|ffmpeg|:heavy_check_mark:||
|OBS|:heavy_check_mark:| 60fps support expected for the next release after 29.1.3|
|VLC|:heavy_check_mark:| You might want to reduce VLC's default 300ms buffer to reduce latency.|
|Zoom|:heavy_check_mark:||

# Windows

|Software|Status|Note|
|--------|:------:|-----|
|OBS|:heavy_check_mark:| 60fps support expected for the next release after 29.1.3|
|VLC|:heavy_check_mark:|Working since firmware 1.2.0|
|Windows Camera|:heavy_check_mark:||
|Zoom|:heavy_check_mark:||

# MacOS

|Software|Status|Note|
|--------|:------:|-----|
|Face Time|:heavy_check_mark:||
|OBS|:heavy_check_mark:||
|Photo Booth|:heavy_check_mark:||
|VLC|:heavy_check_mark:||

Works on all tested MacOS models since Interceptor firmware 1.2.0. Before that M1/M2 models were not working.

# Android
USB video class devices are supported when the Android device supports USB OTG (pretty much all devices with USB-C). However, few apps support the video format of the GB Interceptor.

|Software|Status|Note|
|--------|:------:|-----|
|USB Camera (com.shenyaocn.android.usbcamera)|:heavy_check_mark:||
|USB Camera Viewer (com.homesoft.usb.camera)|:x:| Works, but introduces some unexpected colors.|
|USB OTG camera, Endoscope app (net.usb.usby)|:heavy_check_mark:|Working since firmware 1.2.0|

# iOS
There is no general support for the USB video class on iOS. Maybe Apple will add this in the future...
# Android
USB video class devices are supported when the Android device supports USB OTG (pretty much all devices with USB-C). However, few apps support the video format of the GB Interceptor.

|Software|Status|Note|
|--------|:------:|-----|
|nExt Camera - USB (pl.nextcamera)|:heavy_check_mark:||
|USB Camera (com.shenyaocn.android.usbcamera)|:heavy_check_mark:||
|USB Camera Viewer (com.homesoft.usb.camera)|:x:| Works, but introduces some unexpected colors.|
|USB OTG camera, Endoscope app (net.usb.usby)|:heavy_check_mark:|Working since firmware 1.2.0|

# iOS
There is no general support for the USB video class on iOS. The lightning port cannot even provide power to the GB Interceptor. However, USB-C iPads support the Interceptor since iPadOS 17, so there is hope that with the rise of USB-C iPhones this feature will eventually become available. At the time of writing, the [API for external cameras explicitly only mentions iPads](https://developer.apple.com/documentation/avfoundation/avcapturedevice/devicetype/4172590-external), though.

# iPadOS

External webcams are supported since iPadOS 17 on iPads with USB-C port. The following have been tested on an iPad Pro.

|Software|Status|Note|
|--------|:------:|-----|
|Genki Studio|:heavy_check_mark:|Automatically runs in 60fps without issues.|
|HDMI monitor Orion|:heavy_check_mark:|Automatically runs in 60fps without issues.|


# Linux
It seems like every single software is happy to accept the GB Interceptor. Of course, glitches can be expected in some cases when the software did not expect a 160x144 resolution.

|Software|Status|Note|
|--------|:------:|-----|
|ffmpeg|:heavy_check_mark:||
|OBS|:heavy_check_mark:| 60fps support requires version 30.0.0 or later.|
|VLC|:heavy_check_mark:| You might want to reduce VLC's default 300ms buffer to reduce latency.|
|Zoom|:heavy_check_mark:||


# MacOS

|Software|Status|Note|
|--------|:------:|-----|
|Face Time|:heavy_check_mark:||
|OBS|:heavy_check_mark:||
|Photo Booth|:heavy_check_mark:||
|VLC|:heavy_check_mark:||

Works on all tested MacOS models since Interceptor firmware 1.2.0. Before that M1/M2 models were not working.

# Windows

|Software|Status|Note|
|--------|:------:|-----|
|OBS|:heavy_check_mark:| 60fps support requires version 30.0.0 or later.|
|VLC|:heavy_check_mark:|Working since firmware 1.2.0|
|Windows Camera|:heavy_check_mark:||
|Zoom|:heavy_check_mark:||


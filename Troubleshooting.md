# I can pick the Interceptor in some software, but do not get an image.

If you do not even have get the "Waiting for game..." screen, this can have several reasons. Here are some items to check:

* Try a different USB port, preferably one directly on your PC. The Interceptor is only a USB 1.1 device, but it runs in so-called isochronous mode. This means that the USB bus has to periodically receive new data, which can conflict with other isochronous devices and which can be a problem behind USB hubs. Unfortunately, even ports on your PC can be internally connected to a problematic hub (especially if they are somewhere at the front and not on the back directly connected to your motherboard).
* If the software offers options for the video format, please select the following if available:
  * Image format: NV12
  * Framerate: 29 fps (or smaller number should work)
  * Resolution: 160x144
* Check the [[Host software compatibility]] list to see if it is a known problem. If it is not on the list, you might want to try a software from that list first to rule out compatibility problems here. (Please report if that other software worked, so it can be added to the list.)

# The Interceptor shows "Sorry, I made a mistake."

This indicates that the Interceptor received an event on the bus that made no sense. Usually this means that the game did something unusual which the Interceptor could not follow. Please report this as an issue here and report exactly what game you played, which Game Boy model you used and at which point in the game this happens.

# The Interceptor shows "Sorry, I could not keep up."

This indicates that the Interceptor was not able to follow the game's instructions fast enough. If you were running a Game Boy Color game, this is to be expected and they are not supported by the Interceptor. If it happens during a classical game, please report this as an issue here and report exactly what game you played, which Game Boy model you used and at which point in the game this happens.
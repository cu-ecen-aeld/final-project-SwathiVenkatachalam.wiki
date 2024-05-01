# Introduction

This wiki page will help you build on from our Stereo VisionPi project. We will go through the steps to interface a Logitech C270 camera to RaspberryPi 3B+ via USB and will focus on easily configuring the camera calibration parameters for the stereo system and image rectification. At last, you'll see how to run the entire project smoothly.

# Implementation Steps
## Camera Interfacing and Running it on Buildroot

> Research and understand the V4L2 driver for the Caera device.
> Check if your Camera driver is working fine on Raspbian OS first before moving into Buildroot build system.
> Once you have the application code running on Raspbian OS, it should be fairly simple to make it work on Buildroot.


## Configuring camera calibration parameters for the stereo system and image rectification


## Building Application Code

Pre-requisites:

* Powerup the RaspberryPi.
* Modify the SSID and password in wpa_supplicant.conf in base_externeal -> rootfs_overlay -> etc folder, to match your WiFi network.
* Connect the HDMI monitor and keyboard via the ports in RaspberryPi for a clear visual experience.
* Connect 2 Logitech C270 web camera via USB to the RaspberryPi 3B+.

Perform the steps given below to build the application code:

* Clone this repository by using the command given below:

`git clone https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam.git`

* Clean, Build and Run the code by running the following commands:

`cd final-project-SwathiVenkatachalam`

`cd buildroot`

`make distclean`

`cd ..`

`./build.sh`

Note: Check if the image has been created in the buildroot/output/images/sdcard.img

* Flash the image onto the RPi using Rufus Software
Note: Insert SD card, select image and run.

* Reboot RPi after inserting SD card.
* If you have the HDMI monitor connected you should see the RaspberryPi booted up. Login to Buildroot using username and password. 
* Run ifup wlan0 to turn on Wifi. It will automatically get connected to the SSID mentioned in the config file. 
* Run ./capture to store the captured 30 frames. 


# Future Ideas
* Use Gstreamer to stream video.
* Calculate actual distance of object from camera.


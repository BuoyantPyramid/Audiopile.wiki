Initially, we set up the raspi with NOOBS by following the steps in the [set up guide](https://www.raspberrypi.org/help/noobs-setup/)  

Then ssh'ed in and installed node according to [this guide](https://learn.adafruit.com/node-embedded-development/connecting-via-ssh)

**TODO:** [install zeroconf on the pi](https://learn.adafruit.com/node-embedded-development/connecting-via-ssh) so that our raspberry pi can be accessed automagically over local network at raspberrypi.local

##SD card cloning

More info [here](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

####To copy the sd card to a disk image on your computer (yours might not be "disk2s1"):
```term
sudo dd if=/dev/rdisk2s1 of=~/Documents/pi.img bs=1m
```

####To copy the image onto another sd card:
format the target disk using [SDFormatter](https://www.sdcard.org/downloads/formatter_4/eula_mac/SDFormatter_4.00B.pkg) 

find the correct disk number using diskutil, then unmount it and copy the image to it
```term
diskutil list
diskutil unmountDisk /dev/disk<number>
sudo dd bs=1m if=~/Documents/pi.img of=/dev/rdisk<number>
```

##Turning RPI into a hotspot
do [this](https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/)


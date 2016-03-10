Initially, we set up the raspi with NOOBS by following the steps in the [set up guide](https://www.raspberrypi.org/help/noobs-setup/)  

Then ssh'ed in and installed node according to [this guide](https://learn.adafruit.com/node-embedded-development/connecting-via-ssh)

TODO: [install zeroconf on the pi](https://learn.adafruit.com/node-embedded-development/connecting-via-ssh) so that our raspberry pi can be accessed automagically over local network at raspberrypi.local

To copy the sd card to a disk image on your computer (yours might not be "disk2s1"):
```term
sudo dd if=/dev/rdisk2s1 of=~/Documents/pi.img bs=1m
```

To copy the image onto another sd card:
```term
sudo dd if=/dev/rdisk2s1 of=~/Documents/pi.img bs=1m
```



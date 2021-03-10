# Raspberry Pi 202

### Pi HATs

As mentioned in our previous 101 session, the raspberry pi board is not a microcontroller but a SOC (Single Board Computer), and besides its small size and relatively small power consumption, one of the big differentials from a desktop computer is the ability to attach physical hardwares to the Raspberry Pi’s GPIO pins.

Some examples of external hardwares:
- LED drivers
- Motor drivers
- Microcontrollers
- ADCs and DACs
- Sensors

While you could build your own circuits and develop your own breakout boards, the Raspberry Pi ecosystems presents easy to use add-ons called HATs (Hardware Attached on Top), the equivalent of the Arduino shields.

Since the Raspberry Pi model B, 2 dedicated pins (ID_SD and ID_SC) are presented on the 40W B+ GPIO header that are reserved to read I2C EEPROM memory on the HATs, which allows an automatic configuration of the pins.

### Video Output

> "The Raspberry Pi chipset was originally designed to be a HDMI/graphics co-processor for mobile devices. For that reason, it has quite a bit of 'HDMI horsepower' and can, despite it's small size, play 1080p video at full screen."

The Raspberry Pi 3 model B presents 4 video output modes:

- **HDMI Video:** trough the hdmi connector
- **Composite Video:** trough the 3.5mm 4-pole TRRS connector (Composite Video + Stereo Audio)
- **Display Serial Interface Video:** trough the DSI connector (only works with the official Pi Foundation 7" Touchscreen Display)
- **TFT Video:** trough the GPIO connector

Raspberry Pi Zero - Video Outputs:   
https://learn.adafruit.com/introducing-the-raspberry-pi-zero/video-outputs

**Playing Videos**   

Installed on Raspbian is a command line media player, called OMXPlayer. This is HW accelerated, and can play back many popular audio and video file formats.

You can use it by typing:   
` omxplayer /opt/vc/src/hello_pi/hello_video/test.h264`

**Displaying Images**

The raspbian installation does not come with a way to display images on the command line out of the box. A useful image viewer application is fbi (frame buffer image).

You can install by using the command:   
` sudo apt-get update`  
` sudo apt-get install fbi`

And you can use by typing:  
` sudo fbi -a -noverbose myImage.jpg`

### Audio Output

> "The Broadcom chipset used for the Pi does not have a true analog audio output."

The Raspberry Pi 3 model B presents 4 audio output possibilities:

- **HDMI Audio:** trough the hdmi connector
- **Audio Jack:** trough the 3.5mm 4-pole TRRS connector (Composite Video + Stereo Audio)
- **I2S DAC:**  digital audio capability trough the GPIO connector (I2S Pins)
- **PWM:** faking an  analog audio signal trough the GPIO connector (PWM0_OUT and PWM1_OUT)

Raspberry Pi Zero - Audio Outputs:   
https://learn.adafruit.com/introducing-the-raspberry-pi-zero/audio-outputs

**Playing Audio Files**   

The easiest way of playing audio files in the RPI is using the OMXPlayer application mentioned before.

You can use by typing:   
` omxplayer myAudioFile.mp3`


### AIY Kit

https://aiyprojects.withgoogle.com/


---

Tech Resources
--------------------------------------------------------------------------------

**Raspberry Pi 202**   
[Arduino and p5.js using a Raspberry Pi by Tom](https://itp.nyu.edu/physcomp/labs/labs-serial-communication/lab-arduino-and-p5js-using-a-raspberry-pi/)   
[Can a Raspberry Pi be used as an Arduino?](https://www.youtube.com/watch?v=tQEmtbaO2GY)   

**video / audio**   
[omxplayer - video](https://www.raspberrypi.org/documentation/raspbian/applications/omxplayer.md)   
[omxplayer - audio](https://www.raspberrypi.org/documentation/usage/audio/)     
[aplay](https://linux.die.net/man/1/aplay)   
[sox](http://sox.sourceforge.net/)  
[fbi](https://www.raspberrypi-spy.co.uk/2017/02/how-to-display-images-on-raspbian-command-line-with-fbi/)   
[fbi - man](http://manpages.ubuntu.com/manpages/cosmic/en/man1/fbi.1.html)   

**AIY Kit**   
[voice](https://aiyprojects.withgoogle.com/voice/)   
[vision](https://aiyprojects.withgoogle.com/vision/)     

Tip of the Week:
--------------------------------------------------------------------------------
### Tech Tip:  

Most, if not all, installations of the Raspberry Pi boards come with the same default username and password. While this might help beginners during the basic setup, it also increases the chance for the devices to get hacked.

***Change password***  

You can change your password and username on the preferences menu or by simply entering the command:  
 ```passwd``` on the command line and pressing ```Enter```.  

You'll be prompted to enter your current password to authenticate, and then will be asked for a new password.  
Once you've correctly confirmed your password, you'll be shown a success message:  
```passwd: password updated successfully```    

***Change username***  

Another good tip is to create a different username.  
To add a user you can type in the command line:  
```sudo adduser pete```  

In this case you'll be prompted for a password for the new user ```pete```.  

This simple steps should give you a good start in protecting your device, but if you want to take the extra steps you can follow this guide from Make:  
https://makezine.com/2017/09/07/secure-your-raspberry-pi-against-attackers/

Securing your Raspberry Pi by RPI Foundation:   
https://www.raspberrypi.org/documentation/configuration/security.md
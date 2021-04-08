# Raspberry Pi 101

### Pi Setup
Installing images:   
https://www.raspberrypi.org/documentation/installation/installing-images/README.md

  - [Etcher](https://www.balena.io/etcher/)
  - [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)

Securing your Raspberry Pi:   
https://www.raspberrypi.org/documentation/configuration/security.md

Headless using VNC:   
https://www.raspberrypi.org/magpi/vnc-raspberry-pi/

### GPIO:  
GPIO (general-purpose input/output) refers to the 40-pins along the top edge of the Raspberry Pi board.
It is important to remember that the Pi uses a 3.3v logic level for all *inputs* and *outputs*.

https://www.raspberrypi.org/documentation/usage/gpio/

https://pinout.xyz/#

On terminal type the command ` pinout`    

***blink.py***  
```python
from gpiozero import LED
from time import sleep

led = LED(17)

while True:
    led.on()
    sleep(1)
    led.off()
    sleep(1)
```

---
 
Tech Resources
--------------------------------------------------------------------------------

**Raspberry Pi**  
[Setting Up A Raspberry Pi by Tom](https://itp.nyu.edu/networks/tutorials/setting-up-a-raspberry-pi/)  
[Raspberry Pi tutorials by Adafruit Learning](https://learn.adafruit.com/category/raspberry-pi)  
[Raspberry Pi Foundation Help](https://www.raspberrypi.org/help/)   
[Configuration](https://www.raspberrypi.org/documentation/configuration/)   
[Raspberry Pi Troubleshooting](https://www.raspberrypi.org/learning/troubleshooting-guide/)

**Command Line Interface**  
[Intro to Unix by Allison Parrish](http://www.decontextualize.com/teaching/rwet/introduction-and-unix-tutorial/)  
[Command Line Crash Course](https://learnpythonthehardway.org/book/appendixa.html)

**javascript**  
https://eloquentjavascript.net/  
https://developer.mozilla.org/en-US/docs/Web/JavaScript  
https://nodeschool.io/  

**python**  
https://learnpythonthehardway.org/book/

**Network**  
[ITP Network Connections by Tom](https://itp.nyu.edu/networks/tutorials/itp-network-connections/)  
[ITP WiFi](https://itp.nyu.edu/help/floor/information/connectivity/)   

Tip of the Week:
--------------------------------------------------------------------------------
### Tech Tip  
 **Executable scripts**  
 Have you ever wonder how to make your scripts on the terminal executable?  
 To do so You only need to follow 3 simple steps.

 **1.** Add to the first line of your script a ["shebang"](https://en.wikipedia.org/wiki/Shebang_(Unix))

 ***Node.js:***  
` #!/usr/bin/env node`  
 `console.log('hello world');`  

***Python:***  
` #!/usr/bin/env python`  
 `print('hello world')`  

 **2.** To change the access permissions to your script, just type on the terminal:  

` chmod u+x yourscript`  

 **3.** Run your script with a simple command on the terminal:  

` ./yourscript`

 You should see as a result:  

` -> hello world`

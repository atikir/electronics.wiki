


***

* https://www.raspberrypi.org/documentation/computers/configuration.html#the-raspi-config-tool

* https://cdn.sparkfun.com/assets/learn_tutorials/6/7/6/PiZero_1.pdf

* https://datasheets.raspberrypi.org/rpizero/raspberry-pi-zero-w-reduced-schematics.pdf

* https://pinout.xyz/

***
* https://gpiozero.readthedocs.io/en/stable/index.html


***
Raspberry RTC 

https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time

https://datasheets.maximintegrated.com/en/ds/DS3231.pdf

http://www.intellamech.com/RaspberryPi-projects/rpi_RTCds3231

https://thepihut.com/blogs/raspberry-pi-tutorials/17209332-adding-a-real-time-clock-to-your-raspberry-pi


----

Edit Memory Swap

<code>
dphys-swapfile swapoff

# modify CONF_SWAPSIZE 100 -> 1024 
nano /etc/dphys-swapfile

dphys-swapfile setup
dphys-swapfile swapon
</code>

----





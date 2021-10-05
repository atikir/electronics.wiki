


***

* https://www.raspberrypi.org/documentation/computers/configuration.html#the-raspi-config-tool

* https://cdn.sparkfun.com/assets/learn_tutorials/6/7/6/PiZero_1.pdf

* https://datasheets.raspberrypi.org/rpizero/raspberry-pi-zero-w-reduced-schematics.pdf

* https://pinout.xyz/

***
* https://gpiozero.readthedocs.io/en/stable/index.html


***
Raspberry RTC 

http://www.intellamech.com/RaspberryPi-projects/rpi_RTCds3231

https://thepihut.com/blogs/raspberry-pi-tutorials/17209332-adding-a-real-time-clock-to-your-raspberry-pi

https://www.digikey.com/en/maker/projects/adding-a-real-time-clock-to-raspberry-pi/1d500968ed044a6792497a63d0d7c018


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





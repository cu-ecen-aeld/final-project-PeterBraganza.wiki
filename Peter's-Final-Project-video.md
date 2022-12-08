# Overview
This page provides an overview of Peter's contribution to the AESD Final Project

# Video Outline
Video [link](https://drive.google.com/file/d/1cGZ1fCvxB4U-bGusoT6XNVXjLBkfZ0hB/view?usp=sharing)

The video demonstrates:
* Project Overview
* Buildroot setup 
* UART sample driver
* I2C application code
* Functional Demo

# Challenges
My most difficult challenge when implementing this project were:
* Our initial buildroot setup had issues during boot. It would boot successfully at times but most of the time it would fail. Additionally, the buildroot version we were using did not support the provided UART patch so we switched to a known working buildroot version and continued progress from there.
* With regard to the GPS sensor we were initially unable to fetch data despite testing the UART driver in a similar way the GPS would send data. That is by using a USB to TTL converter to send messages over UART to simulate GPS transmission of data. However, later we found it was an issue in the driver where the baud rate was defined at 115200 instead of 9600 which is the default baud rate for the GPS sensor.

# Lessons Learned
The most important topics I learned from this project were:
* First start with a known functional model of a system before trying to modify it as it will give you a checkpoint from which you can analyze how things are working and move on from there.
* We can write to an I2C device using standard read-write operation given


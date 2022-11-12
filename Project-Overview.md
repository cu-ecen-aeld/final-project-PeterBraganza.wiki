# Overview
For our AESD final project, we have decided to build a client-server-modeled system that sends data collected from the server and sends it to the client for data logging purposes. The client and server will be Beaglebone boards. On the server side, we will have a [SAM-M8Q](https://www.u-blox.com/en/product/sam-m8q-module) sensor and [MMA8452](https://www.sparkfun.com/products/retired/12756) sensor which will use UART and I2C communication respectively. We will target to develop drivers for both UART and I2C. These drivers will be general drivers which can be shared by multiple devices if possible. The remaining application code for GPS and Accelerometer will exist in user space. Additionally, we will be transferring data from the server to the client using socket over a LAN connection.

![image](https://user-images.githubusercontent.com/16706588/200206742-97375d0c-967f-4fa8-90d1-4bba2a18fd53.png)

# Target Build System
For this project, we plan on using Buildroot to develop the Image which will run on the target device. 

# Project Goals
* Buildroot Environment setup to run on beaglebone
* Integrating GPS sensor with beaglebone
  * UART Driver in kernel space
  * GPS application layer code in user space
* Integrating Accelerometer sensor with beaglebone
  * I2C Driver in Kernel space
  * Accelerometer application layer code in user space
* Both drivers should support multiple instances of devices
* Socket code used to transfer GPS and Accelerometer values to client

# Motivation
This project can be used in car monitoring systems to get the GPS and accelerometer values of the moving vehicle. Additionally, it will give us experience with writing driver (I2C and UART) code that runs a hardware target embedded system. 

# Hardware Platform
The hardware component of our project consists of two beaglebone boards and two sensors. As we will be making two drivers, I2C and UART we will be using documentation listed in the [Supported Hardware ](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support) link. This link has resources for both I2C and UART driver development.

# Open Source Projects Used
We will be using Buildroot hosted at [https://github.com/cu-ecen-aeld/assignment-5-PeterBraganza.git](https://github.com/cu-ecen-aeld/assignment-5-PeterBraganza.git)<br>
Buildroot repo: https://github.com/cu-ecen-aeld/final-project-PeterBraganza/wiki<br>
Besides that, we have not looked at open-source projects but will definitely add references to them when we use them.

# Previously Discussed Content
We will be using the buildroot base assignments to get started working on cross-platform development. Also, we will be leveraging the socket code for our project. Both buildroot and the socket code will be modified as per our project requirements.

# New Content
* I2C Driver
* UART Driver
* Use Buildroot to create cross-compiled code code which runs on Beaglebone 

# Shared Material
As of now, we do not intend on using any previous student's code. But, in case that changes we will update this point.

# Source Code Organization
Buildroot Repository will be hosted at [Surya's repo](https://github.com/cu-ecen-aeld/final-project-suryakanteti)

Driver code will be hosted at [Peter's Repo](https://github.com/cu-ecen-aeld/final-project-PeterBraganza.git)

Socket code and Application layer code are hosted at [Sona's Repo](https://github.com/cu-ecen-aeld/final-project-Sona-Subair)

# Group Overview
## Team project members
* Peter Braganza (Peter.Braganza@colorado.edu): 
  * I2C Driver
  * Accelerometer Application layer code
* Surya Kanteti (Venkata.Kanteti@colorado.edu):
  * UART Driver
  * GPS Application layer code
* Sona Subair (Sona.Subair@colorado.edu): 
  * Buildroot Environment setup for beaglebone
  * Socket and Application layer code on Client and Server

# Schedule Page
[Project Schedule](https://github.com/cu-ecen-aeld/final-project-PeterBraganza/wiki/Schedule)

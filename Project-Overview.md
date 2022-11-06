# Overview
For our AESD final project, we have decided to build a client-server modeled system that sends data collected from the server and sends it to the client for data logging purposes. The client and server will be Beaglebone boards. On the server side, we will have a GPS sensor and __ sensor which will use UART and I2C communication respectively. We will target to develop drivers for both UART and I2C. Additionally, we will be transferring data from the server to the client using sockets or UART communication. 

![image](https://user-images.githubusercontent.com/16706588/200200798-3ad8e5f2-6a55-49d1-95cc-62f63f54b84b.png)

# Target Build System
For this project, we plan on using Buildroot to develop the Image which will run on target device 

# Hardware Platform
The hardware component of our project consists of two beaglebone boards and two sensors. As we will be making two drivers, I2C and UART we will be using documentation listed in the [Supported Hardware ](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beagle-Bone-Black-Devicetree-Hardware-Support) link. This link has resources for both I2C and UART driver development.

# Open Source Projects Used
Currently, we have not looked at open-source projects but will definitely add references to them when we use them.

# Previously Discussed Content
We will be using the buildroot base assignments to get started working on cross-platform development. Also, we will be leveraging the socket code for our project. Both buildroot and the socket code will be modified as per our project requirements.

# New Content
The two main components will be the addition of two drivers for sensor communication. Additionally, our cross-compiled code will run on a target system other than that on which it is being development.

# Shared Material
Not sure

# Source Code Organization
Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
## Team project members:
Peter Braganza: Driver dev<br>
Surya Teja: Driver Dev<br>
Sona Subair: socket dev and application layer code<br>

# Schedule Page
[Project Schedule](https://github.com/cu-ecen-aeld/final-project-PeterBraganza/wiki/Schedule)

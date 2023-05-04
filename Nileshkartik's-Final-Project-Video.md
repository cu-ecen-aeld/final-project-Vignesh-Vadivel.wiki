# Overview  
This page provide's an overview of Nileshkartik Ashokkumar's contribution to the AESD Final Project

# Contribution  
* Setup of the Buildroot image along with wifi configurations and SSH for rpi3b.  
  * set up the initial buildroot setup on the RPi3B and added the necessary packages.  
Reference: [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds) 
  * Installed the necessary firmware and the packages necessary for wireless communication on the network with WPA.  
Reference: [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-ConfigurationTCP) 

* Socket Client Communication to Send a Static Image  
  * Initially, we sent a string to verify that our socket server-client communication over TCP was working correctly. Then we sent an image file over socket by sending the image size and then each pixel's information using the system programming paradigm. Experimented by adding a delay on the client side to check if the frames are sent at regular intervals. displayed it using imshow on the image file that was being overwritten at regular intervals.  
Reference: week 4 Content on Coursera on how to set up a native socket server

* Interfacing SSD 1306 OLED (I2C) on the Client Side:  
  * Identified the device on the I2C bus, By using the system programming paradigm and the slave address identified, I wrote a character map for each character to be displayed on the OLED.  
Reference: [link](https://github.com/kjhughes097/pi-ssd1306-oled)

* Interfacing Buzzer (GPIO) on the Client Side:  
  * Used GPIO to turn on the buzzer by simulating a PWM on the GPIO pin when a lane warning is detected.  

# Video Outline  

[link to video](https://drive.google.com/file/d/1ilNFdjDBoOMUdSbSExRlVjgDdlh4yhdK/view?usp=share_link)  

The video demonstrates:  

* Buildroot Setup for RPI3B  
* TCP socket Server-Client Communication and sending image over socket  
* Interfacing of OLED on the Client RPI4B  
* Interfacing of Buzzer on the Client RPI4B  


# Challenges  

My most difficult challenge when implementing this project were:  

* Sending the image file over the socket: Initially, we were sending the image file over the socket without identifying the size of the file, by setting the size to some constant value, which resulted in the data being read improperly at the client side. We later figured out that reading the size of the file was a crucial step before sending the image data over the socket, and by setting a delay on the client side to read the frames periodically, we had to later send an acknowledgement after the frame was received successfully to identify the completion of a frame read.  
* We tried multithreading on the client side, but we couldn't accomplish the data coherency on the image being read since the image size was being read incorrectly on the client side. Since our applications to turn on the buzzer and write OLED data were minimalistic, we thought of polling the data of lane warning detection from the OpenCV algorithm to activate the buzzer and OLED.  


# Lessons Learned  

The most important topics I learned from this project were:

* I2C Interfacing with OLED.  
* Sending Continuous frames captured over TCP socket server Communication.  
# Overview  
The project aims to simulate a lane-keeping assistance system for an ADAS Level 1 autonomous vehicle. Forward-pointing cameras are the eyes of Lane Keeper Assistance. It monitors the lane markers (center and side stripes). The system is implemented to react when the vehicle drifts too close to lane markers. Based on the system, once your car deviates beyond a defined distance from one of the lane markers, LKA springs into action. That action may first inform the driver to act immediately in the form of dashboard data, and a buzzer would be triggered.  

# Goals  
* To develop a loadable kernel module for the camera device and to deploy it in a custom Linux image using buildroot.  
* To establish communication over a socket server for sending real-time frame data.  
* To process incoming frames using OpenCV libraries and to detect unintended lane departures.  
* To interface an OLED display and buzzer alarm for warning.  

# Motivation  
The motivation for this project is to explore the application of embedded Linux in autonomous vehicles and gain knowledge about the underlying communication protocols. We aim to address the real-world problem of detecting instances of driver negligence in an ADAS level 1 system, by leveraging the OpenCV library to analyze images.  

# Block Diagram  
 [Block diagram](https://github.com/cu-ecen-aeld/final-project-Vignesh-Vadivel/blob/master/AESD_Final_Project.pdf)  

# Target Build System  
We will be making use of Buildroot for our target system.  

# Hardware Platform  
The project requires the use of two Raspberry Pi boards. We have obtained a Raspberry Pi 3b+ from the ECEE department E-Store which will be used to host the custom linux kernel  and planning to use the second the Rapsbeery Pi 4b of our own for Image transformation which will be interfaced to an OLED display(SSD 1306) and Buzzer for warning purpose. Logtiech C270 camera will be used to read the lane data for autonomous system.  

# Open Source Projects Used  
[OpenCV library](https://github.com/opencv/opencv.git)

# Previously Discussed Content  
Buildroot environment bringup(Lecture: week 3)  
Embedded Socket Server (Lecture: week 4)  
Driver Development (Lectures: weeks 5 and 6)  

# New Content  
* Building and Integrating the custom Linux image into Raspberry Pi  
* Development of kernel module for Logitech Camera C-270  
* OpenCV library to process the incoming frames  
* Integrating OLED Display and Buzzer alarm  

# Shared Material  
Not Applicable  

# Source Code Organization  
* Buildroot for camera driver can be found [here](https://github.com/cu-ecen-aeld/final-project-Nileshkartik95)  
* Application code for Image processing, socket, OLED can be found [here](https://github.com/cu-ecen-aeld/final-project-Vignesh-Vadivel)  

# Group Overview  
This project is being done in a group of 2.  

# Team project members  
* Nileshkartik Ashokkumar [nias5972@colorado.edu](nias5972@colorado.edu)  
    * Driver development for Camera Module and loading into the custom linux kernel.  
    * Integrating Buzzer alarm for warning.  

* Vignesh Vadivel [viva9969@colorado.edu](viva9969@colorado.edu)  
    * OpenCV algorithms to process the incoming frames.  
    * Development and Integration of I2C driver for OLED display.  

# Schedule Page  
[Project Schedule](https://github.com/users/Vignesh-Vadivel/projects/1/views/1)  


# Reference  
[Lane assistance](https://www.kbb.com/car-advice/lane-keeping-assist/)  
[Synopsis](https://www.synopsys.com/automotive/autonomous-driving-levels.html)  
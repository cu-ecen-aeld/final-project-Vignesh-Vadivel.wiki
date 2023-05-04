# Overview  
The project aims to simulate a lane-keeping assistance system for an ADAS Level 1 autonomous vehicle. Forward-pointing cameras are the eyes of Lane Keeper Assistance. It monitors the lane markers (center and side stripes). The system is implemented to react when the vehicle drifts too close to lane markers. Based on the system, once your car deviates beyond a defined distance from one of the lane markers, LKA springs into action. That action may first inform the driver to act immediately in the form of dashboard data, and a buzzer would be triggered.  

# Contribution  
* Installed OpenCV libraries in the buildroot image on the server side.  
* Installed OpenCV libraries in the Raspbian image on the client side to run the image processing algorithm.  
* Developed an algorithm to segment lanes from the road and did further processing to detect if the vehicle is in-lane or out of the lane.  
* Implemented socket server communication to send frames of image data over the socket to the client. Did basic experiments to understand the communication by sending chunks of data and made sure there is no data loss in it.  
* Implemented multi-threading on the server side with necessary locks to capture the frames from the camera and send them over the socket to the client.  

# Video Outline  
The demo video could be found in this [link.](https://drive.google.com/file/d/1Bzq2YDlp4wvBLrYoxQmB7VGmd1acYwA3/view?usp=share_link)  
* The demo video demonstrates OpenCV on the buildroot image.  
* OpenCV algorithm on the client side.  
* Socket Server communication.  

# Challenges  
* Google::log library was not installed in the Raspbian image and stack overflow suggested to install this **libgoogle-glog-dev** library. Despite installing libgoogle-glog-dev library, the OpenCV version couldn't recognize it. Hence we manually changed a few parameters in the CMAKE flags before generating Makefile to compile OpenCV libraries in the Raspbian image. This debugging took some time as there are only a few cores in the Raspberry PI  to compile the entire OpenCV library.  
* To segment the lanes in the image, initially we tried Hough lines detection and it took a lot of processing time. Hence we are forced to find other algorithms.  
* Initially, We were unable to send continuous frames over the socket properly. It is mainly because the server was not looking for an acknowledgment after writing all bytes of data into the socket. The server has to wait till all chunks of data have been received by the client before sending the next frame. Then we figured out the issue and resolved it.  

# Lessons Learned  
The most important topics I learned from this project were:  
* Better understanding of TCP/IP socket communication between server and client.  
* Learnt to use OpenCV image processing algorithms.  
* Understanding of threads and locks in real-time use cases when sending continuous data.  

# References  
* OpenCV installation on Raspberry PI [link](https://qengineering.eu/install-opencv-4.5-on-raspberry-pi-4.html)  
* Stack overflow to resolve the installation issues [link](https://stackoverflow.com/questions/72154538/opencv-build-error-undefined-reference-to-googleinitvlog3)  
* Starter code for the socket communication [link](https://www.geeksforgeeks.org/socket-programming-cc/)  
* OpenCV installation on buildroot image [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot)  
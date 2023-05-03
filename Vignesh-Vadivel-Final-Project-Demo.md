# Overview  
The project aims to simulate a lane-keeping assistance system for an ADAS Level 1 autonomous vehicle. Forward-pointing cameras are the eyes of Lane Keeper Assistance. It monitors the lane markers (center and side stripes). The system is implemented to react when the vehicle drifts too close to lane markers. Based on the system, once your car deviates beyond a defined distance from one of the lane markers, LKA springs into action. That action may first inform the driver to act immediately in the form of dashboard data, and a buzzer would be triggered.  

# Contribution  
* Installed OpenCV libraries in the buildroot image on the server side.  
* Installed OpenCV libraries in the Raspbian image on the client side to run the image processing algorithm.  
* Developed an algorithm to segment lanes from the road and did further processing to ensure that the vehicle is in-lane or out of lane.  
* Implemented multi-threading on the server side with necessary locks to capture the frames from the camera and send it over the socket to the client.  

# Video Outline  


# Challenges  
* Google::log library was not installed in the Raspbian image and stack overflow suggested to install this **libgoogle-glog-dev** library  
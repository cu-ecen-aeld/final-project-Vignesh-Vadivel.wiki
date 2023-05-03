# Overview  
This Wiki page explains the buildroot configurations needed to install OpenCV libraries in the buildroot image. OpenCV algorithm to detect the lanes in the road. Capturing frames using a camera driver and sending it over the socket to the client.  

# Contribution  
* Installed OpenCV libraries in the buildroot image on the server side.  
* Installed OpenCV libraries in the Raspbian image on the client side to run the image processing algorithm.  
* Developed an algorithm to segment lanes from the road and did further processing to ensure that the vehicle is in-lane or out of lane.  
* Implemented multi-threading in the server side with necessary locks to capture the frames from the camera and send it over the socket to the client.  
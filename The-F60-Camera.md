#The Camera

The camera I'm using for this project is the F60 Allwinner V3 which uses a Sony IMX179s CMOS sensor. I purchased these cameras on sale through aliexpress.com for $25USD/camera. The camera itself runs Camdroid OS, a variant of Android 4.2.2. While there is very little documentation on the camera & camdroid... there is already a community of people who have customized their firmware. 

These are great resources to get started:
* [GoPrawn Forum](https://www.goprawn.com/forum/allwinner-cams/25-allwinner-v3-sony-imx179-s-and-omnivision-ov4689-action-cameras)
* [Dashcam Talk Forum](https://dashcamtalk.com/forum/threads/hacking-q3h-allwinner-v3-camdroid.20507/)

#Firmware 
There are a number of these cameras in the wild and there are a varients of the firmware for each. The F60 cameras I purchased run the Beike variant. 

#Wifi Operation
The camera features a wireless interface which is used for control of the camera through the mobile application. The default operation sets the interface to master mode, creating its own network to connect the mobile device. One of my goals is to change this to allow the interface to use client mode and connect to a local network. This will allow both cameras to be controlled on the same network, synchronously. 

#HTTP and TCP/UDP Control Protocol
After some sniffing of the network traffic between the mobile application and the camera, it appears that videos, pictures, and other files on the devices are accessible through HTTP requests. 
Control of the camera appears to be done through a TCP connection to port 6666, this is where the initial authentication occurs and where commands and responses are sent. In addition, there also appears to be UDP packets sent to the camera from the phone, my guess is that this is a heartbeat to let the camera know it has an active connection. 



 








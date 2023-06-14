# Documentation for SIP Node-red Extension 

## About the NODE-Red Extension  
The node-red Extension is a SIP plugin designed to integrate node-red with SIP so that node-red flows can easily interact with SIP.\
You can create flows to add features such as a simple timer to turn on lights at night:
![lights-flow](https://github.com/Dan-in-CA/node-red-nodes/assets/4706639/eea2a43a-ef68-4afd-88e6-4cd168fea0cb)  
You could experiment with weather based irrigation management algorythms or whatever you like.

The extension uses HTTP POST requests to send commands to SIP and HTTP GET requests to receive data from SIP.  
## To use node-red with SIP
You must have node-red installed on the Raspberry pi running SIP (recomemended) or another system on your local network.\
If node-red is not already installed you can install it from the command line with the folllowing command line:\
[link to nr install script]  

For easy communication with sensors and other devices you may also find an MQTT broker such as **Mosquitto** to be very useful.

## For advanced users



# Note: This does not seem to be required anymore

## Why would I want to open a port?
In general, your STS client will run on a desktop platform like Windows, Linux or Mac OSX. But sometimes it might be the case, that you want to be able to use the android application which should be connected to your desktop device. In order for the mobile application to connect to your desktop device, you will need to open a port on the machine your STS client is running on. In order to do this, please follow the instructions below for your operating system.

## Windows
1. Navigate to Control Panel, System and Security and Windows Firewall.
2. Select Advanced settings and highlight Inbound Rules in the left pane.
3. Right click Inbound Rules and select New Rule.
4. Add the port you need to open and click Next.
5. Add the protocol (TCP) and the port number (3691) into the next window and click Next.
6. Select Allow the connection in the next window and hit Next.
7. Select the network type as you see fit and click Next (selecting all is just fine).
8. Name the rule something meaningful (i.e. STS client) and click Finish.

## Linux
tbd

## Mac OSX
tbd
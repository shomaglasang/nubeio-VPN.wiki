## Overview
This guide describes the steps to create and setup a customer OpenVPN network.

A customer is an organization who has the following:
1. IP-enabled devices (e.g. routers, sensors, network appliances) deployed at private locations. These devices are inaccessible from the Internet.
2. Users (e.g. end-users, network operators) who will access their devices from remote locations in a secure and scalable manner.

The OpenVPN network is a facility that allows Users access to their devices regardless of their location.


## Components
### Server
The server runs Ubuntu 18.04 LTS. The server must have at least one public IP address.
### Certificate Authority (CA)
The CA generates the certificates used by the devices and users to connect to the OpenVPN network. Each customer will have their own CA.
### OpenVPN Server
OpenVPN server is the VPN engine. Each customer will have at least one instance of OpenVPN server. Each instance will be running a dedicate port number (e.g. 1194 for customer B, 1195 for Customer B).
### Firewall
The server uses iptables to prevent cross access between customers. Users can only access their devices.



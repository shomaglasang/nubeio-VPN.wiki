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


## Creating a CA
1. Login to the server as root.
2. Download the latest stable version of easy-rsa from https://github.com/OpenVPN/easy-rsa.
3. Extract the tarball into /etc/easy-rsa-customer_name (replace "customer_name" with the short name of the customer)
4. Change directory to /etc/easy-rsa-customer_name.

`cd /etc/easy-rsa-customer_name`

5. Copy vars.example to vars.

`cp vars.example vars`

6. Edit vars and set the following customer attributes:

set_var EASYRSA_REQ_COUNTRY    "AU"<br/>
set_var EASYRSA_REQ_PROVINCE    "Customer Province"<br/>
set_var EASYRSA_REQ_CITY        "Customer City"<br/>
set_var EASYRSA_REQ_ORG         "Customer Organization Name"<br/>
set_var EASYRSA_REQ_EMAIL       "Customer Contact Email Address"<br/>
set_var EASYRSA_REQ_OU          "Customer Organization Unit"<br/>


7. Initialize the CA.

`./easyrsa init-pki`

8. Build the CA.

`./easyrsa build-ca nopass`

The "nopass" option disables assigning a password that will be asked when signing a certificate. 
Enter the name of the customer when prompted.

`Common Name (eg: your user, host, or server name) [Easy-RSA CA]:
`

The CA root public key is found at /etc/easy-rsa-customer_name/pki/ca.crt. Take note of this file and location.

## Generate the OpenVPN Server Certificate
Each customer shall only have one instance of OpenVPN server. A server certificate is needed to launch an OpenVPN server.
1. Change directory to /etc/easy-rsa-customer_name.
2. Generate a certificate request. The example below will assign "openvpnserver" as the common name of the certificate. You can change it to a name of your preference.

`./easyrsa gen-req openvpnserver nopass`

3. Sign the certificate request.

`./easyrsa sign-req server openvpnserver`

The generated private key will be at /etc/easy-rsa-customer_name/pki/private/openvpnserver.key.
The generated public key will be at /etc/easy-rsa-customer_name/pki/issued/openvpnserver.crt.

Take note of their locations.

4. Generate DH key.

`./easyrsa gen-dh`

The generated DH key will be at /etc/easy-rsa-customer_name/pki/dh.pem

5. Generate the TLS key.

`openvpn --genkey --secret ta.key`

The generated TLS key will be at /etc/easy-rsa-customer_name/ta.key

## Configure and start the OpenVPN Server
1. Change directory to /etc/openvpn.
2. Copy the CA root certificate into the folder.

`cp /etc/easy-rsa-customer_name/pki/ca.crt .`

3. Copy the server private and public keys into /etc/openvpn/server folder.

`cp /etc/easy-rsa-customer_name/pki/private/openvpnserver.key /etc/easy-rsa-customer_name/pki/issued/openvpnserver.crt /etc/openvpn/server`

4. Copy the DH key and TLS key files into the folder.

`cp /etc/easy-rsa-customer_name/pki/dh.pem /etc/easy-rsa-customer_name/ta.key .`

5. Create the client specific configuration directory.

`mkdir -p /etc/openvpn/ccd`

6. 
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
OpenVPN server is the VPN engine. Each customer will have at least one instance of OpenVPN server. Each instance will be running on a dedicated port number (e.g. 1194 for customer B, 1195 for Customer B).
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

9. Create the customer OpenVPN user and device configuration directory.

`mkdir -p /etc/openvpn/client/configs/customer_name/users`

`mkdir -p /etc/openvpn/client/configs/customer_name/devices`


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

6. Edit server.conf file with the lines below.

local 178.128.106.232<br/>
port 1194<br/>
proto udp<br/>
dev tun<br/>
ca /etc/openvpn/ca.crt<br/>
cert /etc/openvpn/server/openvpnserver.crt<br/>
key /etc/openvpn/server/openvpnserver.key<br/>
dh dh.pem<br/>
server 10.8.0.0 255.255.0.0<br/>
ifconfig-pool-persist /var/log/openvpn/ipp.txt<br/>
push "route 10.8.0.0 255.255.0.0"<br/>
client-config-dir /etc/openvpn/ccd<br/>
route 10.8.0.0 255.255.0.0<br/>
keepalive 10 120<br/>
tls-auth ta.key 0<br/>
cipher AES-256-CBC<br/>
auth SHA256<br/>
max-clients 1000<br/>
user nobody<br/>
group nogroup<br/>
persist-key<br/>
persist-tun<br/>
status /var/log/openvpn/openvpn-status.log<br/>
log         /var/log/openvpn/openvpn.log<br/>
log-append  /var/log/openvpn/openvpn.log<br/>
verb 3<br/>
explicit-exit-notify 1<br/>

7. Start OpenVPN server service.

`systemctl start openvpn@server`

## Generate User Certificate and OpenVPN Client Configuration File
Get the name of the OpenVPN user. This can be an email address, username or a textual name. The name must be unique within the customer.

1. Change directory to /etc/easy-rsa-customer_name.
2. Generate a certificate request.

`./easyrsa gen-req customer-user_name nopass`

Replace "customer-user_name" with the actual name of the user.

3. Sign the certificate request.

`./easyrsa sign-req client customer-user_name`

The generated private key will be at /etc/easy-rsa-customer_name/pki/private/customer-user_name.key.
The generated public key will be at /etc/easy-rsa-customer_name/pki/issued/customer-user_name.crt.

Take note of their locations.

4. Change directory to /etc/openvpn/client/configs/customer_name/users
5. Copy the OpenVPN user client config template. Make sure the filename ends with ".ovpn" extension.

`cp /etc/openvpn/client/configs/template/user.ovpn customer-user_name.ovpn`

6. Edit customer-user_name.ovpn. Copy the contents of the user private and public key files generated in step#3 inside the **cert** and **key** tags.

7. Determine the next available IP address from the customer User IP address pool

8. Create/Edit the OpenVPN client specific configuration file in /etc/openvpn/ccd/customer-user_name and add the line below.

`ifconfig-push <ip-address> <ip-address + 1>`

## Generate Device Certificate and OpenVPN Client Configuration File
Get the name of the device. This can be a hostname, a device ID or a textual name. The name must be unique within the customer.

1. Change directory to /etc/easy-rsa-customer_name.
2. Generate a certificate request.

`./easyrsa gen-req customer-device_name nopass`

Replace "customer-device_name" with the actual name of the device.

3. Sign the certificate request.

`./easyrsa sign-req client customer-device_name`

The generated private key will be at /etc/easy-rsa-customer_name/pki/private/customer-device_name.key.
The generated public key will be at /etc/easy-rsa-customer_name/pki/issued/customer-device_name.crt.

Take note of their locations.

4. Change directory to /etc/openvpn/client/configs/customer_name/devices
5. Copy the OpenVPN device client config template. Make sure the filename ends with ".ovpn" extension.

`cp /etc/openvpn/client/configs/template/device.ovpn customer-user_name.ovpn`

6. Edit customer-device_name.ovpn. Copy the contents of the user private and public key files generated in step#3 inside the **cert** and **key** tags.

7. Determine the next available IP address from the customer Device IP address pool

8. Create/Edit the OpenVPN client specific configuration file in /etc/openvpn/ccd/customer-device_name and add the line below.

`ifconfig-push <ip-address> <ip-address + 1>`

## Install OpenVPN Client Configuration File Into A Device
In this procedure, we will use Raspberry PI as the target device.

1. SSH to the device.
2. Update the system package list.

`sudo apt update`

3. Install the OpenVPN client.

`sudo apt install openvpn`

4. Download the device OpenVPN configuration file into /etc/openvpn.

5. Rename the .ovpn file into client.conf file.

`mv /etc/openvpn/customer-device_name /etc/openvpn/client.conf`

6. Start OpenVPN client to connect to the VPN.

`sudo systemctl start openvpn@client`

7. Enable the OpenVPN client to connect at startup

`sudo systemctl enable openvpn@client`

8. Check if the device is able to connect to the VPN using ifconfig and ping commands.

`sudo ifconfig`

The result ofifconfig command must include the openvpn tunnel interface with an assigned IP address (e.g. 10.8.x.x/24)

`ping 10.8.0.1`

The Server VPN IP address must be reachable and responds to PING requests.

## Update Device OpenVPN Configuration File
1. Re-generate device configuration as described in "Generate Device Certificate and OpenVPN Client Configuration File" section.
2. Add the server's root SSH public key into the device root authorized file.

`scp /root/.ssh/id_rsa.pub pi@device_ip:`

`ssh pi@device_ip`

`sudo su`

`cat id_rsa.pub >> /root/.ssh/authorized_keys`

`rm id_rsa.pub`

3. Upload the newly generated device OpenVPN configuration file into the device.

`scp /etc/openvpn/client/configs/customer_name/devices/customer-device_name.ovpn root@10.8.1.69:/etc/openvpn/client.conf`

4. Restart the device OpenVPN client.

`ssh root@device_up "systemctl restart openvpn@client"`

## Network Permission
To prevent cross access between customers and customer devices access other devices, add the following iptables rules.

1. Add the user block rule.

`iptables -I FORWARD -i tun0 -s 10.8.200.13/32 -j DROP`

10.8.200.13 is the user fix VPN IP address.

2. Add the device block rule.

`iptables -I FORWARD -i tun0 -s 10.8.1.0/24 -j DROP`

10.8.1.0/24 is the device VPN IP address pool

3. Add the rule to allow user access to devices.

`iptables -I FORWARD -i tun0 -s 10.8.200.13/32 -d 10.8.1.0/24 -j ACCEPT`

4. Add the rule to allow devices traffic back to user.

`iptables -I FORWARD -i tun0 -s 10.8.1.0/24 -d 10.8.200.13/32 -j ACCEPT`


<br/>If you need to allow 2 devices to access each other, add the following rules.

1. Add the rule to allow device1 access to device2.

`iptables -I FORWARD -i tun0 -s device1_ip -d device2_ip -j ACCEPT`

2. Add the rule to allow device2 access to device1.

`iptables -I FORWARD -i tun0 -s device2_ip -d device1_ip -j ACCEPT`


## Security Best Practices
1. Only allow single session per certificate (Already implemented).
2. Shorten certificate expiration date to 6 months.
3. Regular audit of certificate usage, logins and OpenVPN server logs.
4. Generate regular weekly and monthly reports.
5. Generate an updated CRL when a certificate is revoked.
6. Allow access from whitelisted users (based on IP address)

## Description
The Client OpenVPN Configuration Generator (gvcf) is a utility program that is used mainly to generate a Customer client OpenVPN configuration file, both for user and device clients. The program can also be used to upload/install the generated configuration file into the device and restart the OpenVPN service.

## Executable
/usr/local/bin/gvcf.php

### Workflow
1. Generate the user/device certificates.
2. Generate the user/device OpenVPN configuration file.
3. Create a user/device to customer mapping in database.
4. Allocate the VPN IP address of the user user/device.
5. Generate the user/device client specific configuration file.
6. Upload the device OpenVPN configuration file into the device.
- Only for device.
7. Restart the device OpenVPN service.
- Only for device


## Usage

```
Usage: /usr/local/bin/gvcf.php <-n client_name><-c customer_name>[-hvOVSDUR][-t type][-D client_description]
 [-d device_vpn_ip_pool_network][-u user_vpn_ip_pool_network][-I device_ssh_ip][-P device_ssh_port]
 [-N device_ssh_username][-X device_ssh_password]
  Where:
    h = Show help
    v = Verbose
    O = Overwrite existing configs/cert/key
    V = Do not create client VPN config
    S = Do not create client specific config
    D = Do not add client to DB
    t = Type (device|user). Default to device
    n = Client common name
    D = Client description
    c = Customer name
    d = Device VPN IP pool network. Default to 10.8.1
    u = User VPN IP pool network. Defalt 10.8.200
    U = Upload VPN client configuration into device
    R = Restart device VPN client service
    a = VPN Server IP address
    p = VPN Server Port
    I = Device SSH IP address
    P = Device SSH Port. Default to 22
    N = Device SSH Username. Default to pi
    X = Device SSH Password.
    C = Check customer device certificate expiry.
    x = Generate and update device config with expired certificate.
    m = Certificate due to expire in n days. Default to 1.
    L = Check from list of online devices.
    F = Check from list of devices in a CSV file.
    B = Bulk generate and install device configs from a CSV file.
    l = List of devices in a CSV file for bulk update/install.
    G = When used with bulk (B), generate and install otherwise no changes.
```

## Commands
### 1. Generate a device OpenVPN configuration file
Generate the OpenVPN configuration file for the device with the assigned name **device123** of customer with the name **cba**. A client-customer mapping will be created. The generated configuration file will not be uploaded or installed to the device. The location or path of the generated configuration file and the device assigned VPN IP address is shown in the output.
```
Example:
/usr/local/bin/gvcf.php -c cba -n device123
```
```
Output:
Starting /usr/local/bin/gvcf.php
- Generating client VPN configuration.
-- Generated: /etc/openvpn-cba/client/configs/devices/device123.ovpn
- Generating client specific configuration.
-- Start VPN IP Pool: 10.8.1
-- End VPN IP Pool: 10.8.200
-- Clients found: 21
-- Last assigned IP: [10.8.1.81]
-- Next Available IP: [10.8.1.85]
- Adding client/customer mapping to database.
-- Client(device) 'device123' added under Customer 'cba'.
Done.
```
### 2. Generate a device OpenVPN configuration file and upload to the device
Generate the device OpenVPN configuration file and upload to device ``device123``. The device VPN IP address is shown in the output.
```
Example:
/usr/local/bin/gvcf.php -c cba -n device123 -U -R -I 10.8.1.69 -N pi -X PASSWORD
```
Output:
```
Starting /usr/local/bin/gvcf.php
- Generating client VPN configuration.
-- Generated: /etc/openvpn-cba/client/configs/devices/device123.ovpn
- Generating client specific configuration.
-- Start VPN IP Pool: 10.8.1
-- End VPN IP Pool: 10.8.200
-- Clients found: 21
-- Last assigned IP: [10.8.1.81]
-- Next Available IP: [10.8.1.85]
- Adding client/customer mapping to database.
-- Client(device) 'device123' added under Customer 'cba'.
- Uploading client VPN configuration (/etc/openvpn-cba/client/configs/devices/device123.ovpn) to device.
- Restarting client VPN.
Done.
```
### 3. Upload the device OpenVPN configuration file
Upload an existing OpenVPN configuration file of device ``device123``.
```
Example:
/usr/local/bin/gvcf.php -c cba -n device123 -V -S -D -U -R -I 10.8.1.69 -N pi -X N00BRCRC
```
Output:
```
Starting /usr/local/bin/gvcf.php
- Uploading client VPN configuration (/etc/openvpn-cba/client/configs/devices/device123.ovpn) to device.
- Restarting client VPN.
Done.
```
### 4. Generate a user OpenVPN configuration file.
Generate the OpenVPN configuration file of user ``user123`` under customer ``cba``. The location or path of the generated OpenVPN configuration file and the user assigned VPN IP address is shown in the result.
```
Example:
/usr/local/bin/gvcf.php -c cba -n user123 -t user
```
Output:
```
Starting /usr/local/bin/gvcf.php
- Generating client VPN configuration.
-- Generated: /etc/openvpn-cba/client/configs/users/user123.ovpn
- Generating client specific configuration.
-- Start VPN IP Pool: 10.8.200
-- End VPN IP Pool: 10.8.255
-- Clients found: 2
-- Last assigned IP: [10.8.200.13]
-- Next Available IP: [10.8.200.17]
- Adding client/customer mapping to database.
-- Client(user) 'user123' added under Customer 'cba'.
Done.
```
#### 5. Generate and Install Configuration For Online Devices With Expiring Certificates
Generate the OpenVPN configuration file of online devices with expiring certificates and automatically install to the device. This command is intended to be invoked from a cron job at certain schedule (e.g. daily) to ensure the devices have the updated configuration files.

Only devices that are connected to the VPN (e.g. online) are checked and updated. The list of online devices are shown in the VPN monitor website http://178.128.106.232.
```
Example:
/usr/local/bin/gvcf.php -c cba -C -m 2 -p 1196 -X N00BRCRC -x
```

The command above uses the following options:
* Check devices under customer "cba"
* Option "-C" specifies to check for devices with expiring certificates.
* Option "-m 2" set the device certificate expiration date 2 days from the actual expiration date. If the expiration date passed the current date, the device configuration is considered expired.
* Option "-p 1196" specifies port 1196 as the server port to be used in the new configuration file.
* Option "-X N00BRCRC" specifies the SSH password that will be used to login to the device. The default SSH username is "pi".
* Option "-x" tells the script to generate a new configuration for expired devices and install them. Without this option, the script will not generate and install. It only shows devices with expiring/expired certificates.


The following crontab entry runs daily at 1AM. Generate a new configuration and install to devices that will expire the next day. 
```
0 1 * * * /usr/local/bin/gvcf.php -c ca -C -m 1 -p 1196 -X N00BRCRC -x
```
The script emits runtime messages that can be see from the system log. They are useful for conducting an audit or troubleshooting.

#### 6. Generate and Install Device Configurations In Bulk
This command is used to generate and install configurations for multiple devices in a single command. This is intended for customers with huge number of devices (e.g. in hundreds or thousands). The command reads the list of devices from a CSV file.

The following is a sample device CSV file.
```
device_name,description,type,ssh_ip,ssh_port,ssh_username,ssh_password
test-d1,"Test-D1 device",device,,,,
test-d2,"Test-D2 device",device,,,,
test-d3,"Test-D3 device",device,123.209.238.136,2012,pi,N00BRCRC
#test-d4,"Test-D4 device",device,123.209.111.19,2023,pi,N00BRCRC
```

* The first line is the header. It tells the format of each entry (row) in the file. The script ignores the contents of this line.
* The script generates the configuration of devices "test-d1" and "test-d2" but does not install them.
* The script generates the configuration of device "test-d3" and install it via SSH.
* The script skips entries/rows that start with a #. Nothing is done for device "test-d4".

```
Example:
/usr/local/bin/gvcf.php -c cba -B -l device.csv
```
The command above uses the following options:
* Generates devices under customer "cba"
* Option "-B" instructs the script to read the list of devices from a CSV file.
* Option "-l device.csv" specifies the filename and path of the CSV file.
* Any existing configurations (e.g. certificates, keys) are overwritten.


The script emits logs that tells the status of each device, wether the configuration is successfully generated and installed.
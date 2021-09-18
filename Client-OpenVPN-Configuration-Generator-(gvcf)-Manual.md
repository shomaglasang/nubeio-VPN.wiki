## Description
The Client OpenVPN Configuration Generator (gvcf) is a utility program that is used mainly to generate a Customer client OpenVPN configuration file, both for user and device clients. The program can also be used to upload/install the generated configuration file into the device and restart the OpenVPN service.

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
Usage: ./gvcf.php <-n client_name><-c customer_name>[-hvOVSDUR][-t type][-D client_description]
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
    I = Device SSH IP address
    P = Device SSH Port. Default to 22
    N = Device SSH Username. Default to pi
    X = Device SSH Password.
```

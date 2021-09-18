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


## Options and Parameters



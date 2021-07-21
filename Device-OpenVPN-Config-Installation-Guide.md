1. Login to the server.
2. Go to /etc/easy-rsa-ca directory
3. Generate the new client certificate using the commands below. Replace <device-name> with the name
of the device or UUID

./easyrsa gen-req <device-name> nopass
./easyrsa sign-req client <device-name>

The public key will be stored in /etc/easy-rsa-ca/pki/issued/<device-name>.crt
The private key will be stored in /etc/easy-rsa-ca/pki/private/<device-name>.key

4. Create the ovpn config file using the template.
4.1. Go to /etc/openvpn/client/configs
4.2. Create a new folder or <device-name> and copy the contents of the folder 'template'

cp -fR template <device-name>

4.3. Go to the newly created directory
4.4. Rename device.ovpn into <device-name>.ovpn

mv device.ovpn <device-name>.ovpn

4.5. Edit <device-name>.ovpn. Copy the contents of /etc/easy-rsa-ca/pki/issued/<device-name>.crt
and /etc/easy-rsa-ca/pki/private/<device-name>.key side the <cert> and <key> tags.

5. Allocate a fixed address for <device-name>.
5.1. Go to /etc/openvpn/ccd
5.2. Create/edit a new file <device-name>
5.3. Add the line below. Determine the IP from the customer IP address pool.

ifconfig-push <ip-address> <ip-address + 1>

Use the addressing scheme described in https://openvpn.net/community-resources/configuring-client-specific-rules-and-access-policies/

6. Add the customer-device mapping into the database.
6.1. Login to mysql server

mysql -u root -p

password: mysql*pw1001

6.2. Connect to vpn database

use vpn;

6.3. Get the customer ID from the customers table.

select * from customers;

6.4. Insert a new record for <device-name>.

insert into devices(customer_id,name,common_name,created_at,updated_at) values(4,'<device-name>','<device-name>', now(),now());

7. Upload/install/copy <device-name>.ovpn into /etc/openvpn/client.conf of the device.

8. Start/restart the device openvpn client to connect to the server with the new configuration.

sudo systemctl start openvpn@client


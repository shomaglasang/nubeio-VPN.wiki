## OpenVPN Client

`dev tun`<br/>
`persist-tun`<br/>
`persist-key`<br/>
`cipher AES-256-CBC`<br/>
`auth SHA256`<br/>
`tls-client`<br/>
`client`<br/>
`resolv-retry infinite`<br/>
`remote a.b.c.d nnnn udp4`<br/>
`remote-cert-tls server`<br/>

`pull`<br/>
`<ca>`<br/>
`</ca>`<br/>
`<cert>`<br/>
`</cert>`<br/>
`<key>`<br/>
`</key>`<br/>
`key-direction 1`<br/>
`<tls-auth>`<br/>
`</tls-auth>`<br/>


## OpenVPN Client Static IP

`ifconfig-push ip-1 ip-2`
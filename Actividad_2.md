Práctica 3 · Autenticación centralizada con RADIUS en la pasarela
-
Antes de empezar
srv-radius: 
ip -br a
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:fea5:30e8/64 fe80::a00:27ff:fea5:30e8/64
enp0s8           UP             fe80::a00:27ff:fe44:4b8a/64
```
ls /etc/netplan/
```text
00-installer-config.yaml
```
sudo nano /etc/netplan/00-installer-config.yaml
```text
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 10.0.20.40/24
```

Guarda con Ctrl + O para guardar y Ctrl + X para salir a la terminal

sudo netplan apply
ip -br a
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:fea5:30e8/64 fe80::a00:27ff:fea5:30e8/64
enp0s8           UP             10.0.20.40/24 fe80::a00:27ff:fe44:4b8a/64
```
Después, haz ping -c2 10.0.20.40 desde dmz:
```text
PING 10.0.20.40 (10.0.20.40) 56(84) bytes of data.
64 bytes from 10.0.20.40: icmp_seq=1 ttl=64 time=4.99 ms
64 bytes from 10.0.20.40: icmp_seq=2 ttl=64 time=5.95 ms

--- 10.0.20.40 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1000ms
rtt min/avg/max/mdev = 4.989/5.468/5.948/0.479 ms
```
# Parte 1 · El servidor srv-radius

## 1.1 Direccionamiento

ip -br a
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:fea5:30e8/64 fe80::a00:27ff:fea5:30e8/64
enp0s8           UP             10.0.20.40/24 fe80::a00:27ff:fe44:4b8a/64
```
sudo nano /etc/nftables.conf
```text
#!/usr/sbin/nft -f

flush ruleset

define EXT = "enp0s8"
define LAN = "enp0s9"
define MGMT = "enp0s3"
define VPN = "tun0"
define HMI = 10.0.20.20

table inet filter {
	chain input {
		type filter hook input priority 0; policy drop;
		ct state established, related accept
		iif "lo" accept
		iifname $EXT udp dport 1194 accept
		iifname { $LAN, $MGMT } tcp dport 22 accept
		iifname $VPN icmp type echo-request accept
		iifname $LAN icmp type echo-request accept
	}
	chain forward {
		type filter hook forward priority 0; policy drop;
		ct state established, related accept
		iifname $VPN oifname $LAN ip daddr $HMI tcp dport 22 accept
		iifname $VPN oifname $LAN ip daddr $HMI icmp type echo-request accept
	}
}
```

Guarda con Ctrl + O para guardar y Ctrl + X para salir a la terminal

sudo nft -f /etc/nftables.conf

ping -c2 10.0.20.1
```text
PING 10.0.20.40 (10.0.20.40) 56(84) bytes of data.
64 bytes from 10.0.20.40: icmp_seq=1 ttl=64 time=0.182 ms
64 bytes from 10.0.20.40: icmp_seq=2 ttl=64 time=0.071 ms

--- 10.0.20.40 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1054ms
rtt min/avg/max/mdev = 0.071/0.126/0.182/0.055 ms
srv-radius@srv-radius:~$ ping -c2 10.0.20.1
PING 10.0.20.1 (10.0.20.1) 56(84) bytes of data.

--- 10.0.20.1 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1047ms

srv-radius@srv-radius:~$ ping -c2 10.0.20.1
PING 10.0.20.1 (10.0.20.1) 56(84) bytes of data.
64 bytes from 10.0.20.1: icmp_seq=1 ttl=64 time=2.80 ms
64 bytes from 10.0.20.1: icmp_seq=2 ttl=64 time=2.55 ms

--- 10.0.20.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 2.545/2.671/2.798/0.126 ms
```
## 1.2 Instalar FreeRADIUS y conocer sus ficheros

sudo apt update

sudo apt install -y freeradius freeradius-utils

sudo systemctl stop freeradius

systemctl is-active freeradius
```text
inactive
```
## 1.3 Declarar dmz-vpn como cliente RADIUS

openssl rand -base64 24

sudo nano /etc/freeradius/3.0/clients.conf ; (al final)
```text
client dmz-vpn {
    ipaddr    = 10.0.20.1
    secret    = (lo generdo en "openssl rand -base64 24")
    shortname = dmz-vpn
}
```

Guarda con Ctrl + O para guardar y Ctrl + X para salir a la terminal

## 1.4 Dar de alta usuarios

sudo nano /etc/freeradius/3.0/mods-config/files/authorize
```text
tecnico01   Cleartext-Password := "(XXXX)"
tecnico02   Cleartext-Password := "(XXXX)"
```

## 1.5 Probar el servidor antes de conectar nada
terminal 1 (alt+f1)
sudo freeradius -X
terminal 2 alt+f2)
radtest tecnico01 (XXXX) 127.0.0.1 0 testing123
```text
Sent Access-Request Id 0 from 0.0.0.0:47621 to 127.0.0.1:1812 length 79
	User-Name = "tecnico01"
	User-Password = "(XXXX)"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 0
	Message-Authenticator = 0x00
	Cleartext-Password = "(XXXX)"
Received Access-Accept Id 0 from 127.0.0.1:1812 to 127.0.0.1:47621 length 38
	Message-Authenticator = 0x85999d8638df5570181f0428fec60959
```
Ahora con la contraseña mal:
radtest tecnico01 5364 127.0.0.1 0 testing123
```text
Sent Access-Request Id 162 from 0.0.0.0:59934 to 127.0.0.1:1812 length 79
	User-Name = "tecnico01"
	User-Password = "5364"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 0
	Message-Authenticator = 0x00
	Cleartext-Password = "5364"
Received Access-Reject Id 162 from 127.0.0.1:1812 to 127.0.0.1:59934 length 38
	Message-Authenticator = 0x646d08f2a28c67a0c8501cbe6a5bc525
(0) -: Expected Access-Accept got Access-Reject
```
Ahora con el secreto mal:
radtest tecnico01 (XXXX) 127.0.0.1 0 FRS1243
```text
Sent Access-Request Id 4 from 0.0.0.0:58169 to 127.0.0.1:1812 length 79
	User-Name = "tecnico01"
	User-Password = "(XXXX)"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 0
	Message-Authenticator = 0x00
	Cleartext-Password = "(XXXX)"
Sent Access-Request Id 4 from 0.0.0.0:58169 to 127.0.0.1:1812 length 79
	User-Name = "tecnico01"
	User-Password = "(XXXX)"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 0
	Message-Authenticator = 0x00
	Cleartext-Password = "(XXXX)"
Sent Access-Request Id 4 from 0.0.0.0:58169 to 127.0.0.1:1812 length 79
	User-Name = "tecnico01"
	User-Password = "(XXXX)"
	NAS-IP-Address = 127.0.1.1
	NAS-Port = 0
	Message-Authenticator = 0x00
	Cleartext-Password = "(XXXX)"
(0) No reply from server for ID 4 socket 3
```
Ahora volvemos al terminal 1 y ponemos a radius activo
sudo systemctl enable --now freeradius
```text
Synchronizing state of freeradius.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable freeradius
```
systemctl is-active freeradius
```text
active
```
# Parte 2 · Conectar la pasarela con RADIUS

## 2.1 Instalar el plugin

sudo apt update

sudo apt install -y openvpn-auth-radius

ls -l /usr/lib/openvpn/radiusplugin.so
```text
-rw-r--r-- 1 root root 252168 Nov 11  2025 /usr/lib/openvpn/radiusplugin.so
```
## 2.2 Configurar el plugin

sudo nano /etc/openvpn/server/radiusplugin.cnf
```text
NAS-Identifier=dmz
Service-Type=5
Framed-Protocol=1
NAS-Port-Type=5
NAS-IP-Address=10.0.20.1
OpenVPNConfig=/etc/openvpn/server/server.conf
subnet=255.255.255.0
overwriteccfiles=false
nonfatalaccounting=false

server
{
    acctport=1813
    authport=1812
    name=10.0.20.40
    retry=1
    wait=1
    sharedsecret=Ynvka/2INo/FD8CCuHqx207Rxw3/caOw
}
```
Guarda con Ctrl + O para guardar y Ctrl + X para salir a la terminal

sudo chown root:root /etc/openvpn/server/radiusplugin.cnf

sudo chmod 600 /etc/openvpn/server/radiusplugin.cnf

ls -l /etc/openvpn/server/radiusplugin.cnf
```text
-rw------- 1 root root 331 Dec  3 21:55 /etc/openvpn/server/radiusplugin.cnf
```
## 2.3 Cambios en server.conf

sudo nano /etc/openvpn/server/server.conf

```text
port 1194
proto udp
dev tun
topology subnet
server 10.8.0.0 255.255.255.0
push "route 10.0.20.0 255.255.255.0"
ca ca.crt
cert vpn-gw.crt
key vpn-gw.key
dh none
tls-crypt ta.key
remote-cert-tls client
crl-verify crl.pem
data-ciphers AES-256-GCM:AES-128-GCM
tls-version-min 1.2
user nobody
group nogroup
persist-key
persist-tun
keepalive 10 120
verb 3
plugin /usr/lib/openvpn/radiusplugin.so /etc/openvpn/server/radiusplugin.cnf
```
Guarda con Ctrl + O para guardar y Ctrl + X para salir a la terminal

sudo systemctl restart openvpn-server@server

sudo journalctl -u openvpn-server@server -n 20 --no-pager
```text
dic 03 22:18:50 dmz openvpn[6439]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
dic 03 22:18:50 dmz openvpn[6439]: MULTI IO: MULTI_IO INIT maxclients=1024 maxevents=1029
dic 03 22:18:50 dmz openvpn[6439]: Initialization Sequence Completed
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 VERIFY KU OK
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 Validating certificate extended key usage
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 ++ Certificate has EKU (str) TLS Web Client Authentication, expects TLS Web Client Authentication
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 VERIFY EKU OK
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 VERIFY OK: depth=0, CN=tecnico01
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_VER=2.7.0
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_PLAT=linux
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_TCPNL=1
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_MTU=1600
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_NCP=2
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_CIPHERS=AES-256-GCM:AES-128-GCM
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 peer info: IV_PROTO=2974
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 TLS Error: Auth Username/Password was not provided by peer
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 TLS Error: TLS handshake failed
dic 03 22:19:35 dmz openvpn[6439]: Warning buffer of freed TLS session is still in use (tls_wrap.work.data)
dic 03 22:19:35 dmz openvpn[6439]: udp4:203.0.113.50:49570 SIGUSR1[soft,tls-error] received, client-instance restarting
```
## 2.4 Cambio en el cliente

En el cliente: 
cd /home/cliente/vpn-torrent
sudo nano cliente.conf
```text
client
dev tun
proto udp
remote 203.0.113.10 1194
auth-user-pass
auth-nocache
nobind
persist-key
persist-tun

ca ca.crt
cert tecnico01.crt
key tecnico01.key
tls-crypt ta.key
remote-cert-tls server

data-ciphers AES-256-GCM:AES-128-GCM
verb 3
```

Guarda con Ctrl + O para guardar y Ctrl + X para salir a la terminal

# Parte 3 · Conectar y comprobar

En srv-radius:
sudo systemctl stop freeradius

sudo freeradius -X
```text
...
Listening on auth address 127.0.0.1 port 18120 bound to server inner-tunnel
Listening on auth address * port 1812 bound to server default
Listening on acct address * port 1813 bound to server default
Listening on auth address :: port 1812 bound to server default
Listening on acct address :: port 1813 bound to server default
Listening on proxy address * port 60439
Listening on proxy address :: port 59249
Ready to process requests
```
En dmz:
sudo journalctl -fu openvpn-server@server
```text
[sudo: authenticate] Password:
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 peer info: IV_PLAT=linux
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 peer info: IV_TCPNL=1
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 peer info: IV_MTU=1600
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 peer info: IV_NCP=2
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 peer info: IV_CIPHERS=AES-256-GCM:AES-128-GCM
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 peer info: IV_PROTO=2974
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 TLS Error: Auth Username/Password was not provided by peer
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 TLS Error: TLS handshake failed
dic 03 22:27:11 dmz openvpn[6439]: Warning buffer of freed TLS session is still in use (tls_wrap.work.data)
dic 03 22:27:11 dmz openvpn[6439]: udp4:203.0.113.50:38207 SIGUSR1[soft,tls-error] received, client-instance restarting
```
En el cliente:
cd ~/vpn-torrent && sudo openvpn --config cliente.conf
```text
2026-12-03 22:45:19 DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted across restarts.
2026-12-03 22:45:19 Note: --cipher is not set. OpenVPN versions before 2.5 defaulted to BF-CBC as fallback when cipher negotiation failed in this case. If you need this fallback please add '--data-ciphers-fallback BF-CBC' to your configuration and/or add BF-CBC to --data-ciphers. E.g. --data-ciphers AES-256-GCM:AES-128-GCM:BF-CBC
2026-12-03 22:45:19 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] [DCO]
2026-12-03 22:45:19 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-03 22:45:19 DCO version: 7.0.0-44-generic #44-Ubuntu SMP PREEMPT_DYNAMIC Fri Nov  6 02:38:04 UTC 2026
Enter Auth Username:
```
pones el tecnico01 y su contraseña

## 3.1 Conexión correcta

ip -br a show tun0
```text
tun0             UP             10.8.0.2/24 fe80::5c40:4aec:cf8f:1a5c/64
```

ssh srv-hmi@10.0.20.20 
```text
cliente@cliente:~$ ssh srv-hmi@10.0.20.20
srv-hmi@10.0.20.20's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of jue 03 dic 2026 22:55:27 UTC

  System load:  0.0                Processes:               110
  Usage of /:   45.2% of 11.21GB   Users logged in:         1
  Memory usage: 16%                IPv4 address for enp0s8: 10.0.20.20
  Swap usage:   0%


El mantenimiento de seguridad expandido para Applications está desactivado

Se pueden aplicar 83 actualizaciones de forma inmediata.
12 de estas son actualizaciones de seguridad estándares.
Para ver estas actualizaciones adicionales, ejecute: apt list --upgradable

Active ESM Apps para recibir futuras actualizaciones de seguridad adicionales.
Vea https://ubuntu.com/esm o ejecute «sudo pro status»

Failed to connect to https://changelogs.ubuntu.com/meta-release-lts. Check your Internet connection or proxy settings


Last login: Thu Dec  3 18:11:58 2026 from 10.8.0.2
srv-hmi@srv-hmi:~$ exit
logout
Connection to 10.0.20.20 closed.
cliente@cliente:~$
```
cliente: 
```text
:AES-128-GCM:BF-CBC
2026-12-03 22:47:04 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] [DCO]
2026-12-03 22:47:04 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-03 22:47:04 DCO version: 7.0.0-44-generic #44-Ubuntu SMP PREEMPT_DYNAMIC Fri Nov  6 02:38:04 UTC 2026
Enter Auth Username: tecnico01
Enter Auth Password: ••••
2026-12-03 22:47:16 TCP/UDP: Preserving recently used remote address: [AF_INET]203.0.113.10:1194
2026-12-03 22:47:16 Socket Buffers: R=[212992->212992] S=[212992->212992]
2026-12-03 22:47:16 UDPv4 link local: (not bound)
2026-12-03 22:47:16 UDPv4 link remote: [AF_INET]203.0.113.10:1194
2026-12-03 22:47:16 TLS: Initial packet from [AF_INET]203.0.113.10:1194, sid=eb630622 927803df
2026-12-03 22:47:16 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
2026-12-03 22:47:16 VERIFY KU OK
2026-12-03 22:47:16 Validating certificate extended key usage
2026-12-03 22:47:16 ++ Certificate has EKU (str) TLS Web Server Authentication, expects TLS Web Server Authentication
2026-12-03 22:47:16 VERIFY EKU OK
2026-12-03 22:47:16 VERIFY OK: depth=0, CN=vpn.torrent.local
2026-12-03 22:47:16 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, signature: RSA-SHA256, peer signing digest/type: rsa_pss_rsae_sha256 RSASSA-PSS, key agreement: X25519MLKEM768
2026-12-03 22:47:16 [vpn.torrent.local] Peer Connection Initiated with [AF_INET]203.0.113.10:1194
2026-12-03 22:47:16 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
2026-12-03 22:47:16 TLS: tls_multi_process: initial untrusted session promoted to trusted
2026-12-03 22:47:16 PUSH: Received control message: 'PUSH_REPLY,route 10.0.20.0 255.255.255.0,route-gateway 10.8.0.1,topology subnet,ping 10,ping-restart 120,ifconfig 10.8.0.2 255.255.255.0,peer-id 0,cipher AES-256-GCM,protocol-flags cc-exit tls-ekm dyn-tls-crypt,tun-mtu 1500'
2026-12-03 22:47:16 OPTIONS IMPORT: --ifconfig/up options modified
2026-12-03 22:47:16 OPTIONS IMPORT: route options modified
2026-12-03 22:47:16 OPTIONS IMPORT: route-related options modified
2026-12-03 22:47:16 OPTIONS IMPORT: tun-mtu set to 1500
2026-12-03 22:47:16 net_route_v4_best_gw query: dst 0.0.0.0
2026-12-03 22:47:16 net_route_v4_best_gw result: via 10.0.2.2 dev enp0s3
2026-12-03 22:47:16 net_route_v4_best_gw query: dst 203.0.113.10
2026-12-03 22:47:16 net_route_v4_best_gw result: via 0.0.0.0 dev enp0s8
2026-12-03 22:47:16 net_iface_new: add tun0 type ovpn
2026-12-03 22:47:16 DCO device tun0 opened
2026-12-03 22:47:16 ovpn-dco device [tun0] opened
2026-12-03 22:47:16 net_iface_mtu_set: mtu 1500 for tun0
2026-12-03 22:47:16 net_iface_up: set tun0 up
2026-12-03 22:47:16 net_addr_v4_add: 10.8.0.2/24 dev tun0
2026-12-03 22:47:16 net_route_v4_add: 10.0.20.0/24 via 10.8.0.1 dev [NULL] table 0 metric 200
2026-12-03 22:47:16 Initialization Sequence Completed
2026-12-03 22:47:16 Data Channel: cipher 'AES-256-GCM', peer-id: 0
2026-12-03 22:47:16 Timers: ping 10, ping-restart 120
2026-12-03 22:47:16 Protocol options: protocol-flags cc-exit tls-ekm dyn-tls-crypt
```
DMZ: 

```text
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 TLS Auth Error: Auth Username/Password verification failed for peer
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 TLS: tls_multi_process: initial untrusted session promoted to semi-trusted
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 Delayed exit in 5 seconds
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 SENT CONTROL [UNDEF]: 'AUTH_FAILED' (status=1)
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 SENT CONTROL [tecnico01]: 'AUTH_FAILED' (status=1)
dic 03 22:46:06 dmz openvpn[6443]: Thu Dec  3 22:46:06 2026 Error: RADIUS-PLUGIN: BACKGROUND  AUTH: Auth failed!.
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, signature: RSA-SHA256, peer temporary key: 768 bits X25519MLKEM768, peer signing digest/type: rsa_pss_rsae_sha256 RSASSA-PSS, key agreement: X25519MLKEM768
dic 03 22:46:06 dmz openvpn[6439]: udp4:203.0.113.50:39567 [tecnico01] Peer Connection Initiated with [AF_INET]203.0.113.50:39567
dic 03 22:46:09 dmz openvpn[6439]: read UDPv4 [ECONNREFUSED]: Connection refused (fd=7,code=111)
dic 03 22:46:11 dmz openvpn[6439]: udp4:203.0.113.50:39567 SIGTERM[soft,delayed-exit] received, client-instance exiting
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 VERIFY KU OK
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 Validating certificate extended key usage
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 ++ Certificate has EKU (str) TLS Web Client Authentication, expects TLS Web Client Authentication
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 VERIFY EKU OK
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 VERIFY OK: depth=0, CN=tecnico01
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_VER=2.7.0
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_PLAT=linux
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_TCPNL=1
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_MTU=1600
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_NCP=2
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_CIPHERS=AES-256-GCM:AES-128-GCM
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 peer info: IV_PROTO=2974
dic 03 22:46:23 dmz openvpn[6439]: Thu Dec  3 22:46:23 2026 RADIUS-PLUGIN: FOREGROUND THREAD: New user.
dic 03 22:46:23 dmz openvpn[6443]: Thu Dec  3 22:46:23 2026 RADIUS-PLUGIN: No attributes Acct Interim Interval or bad length.
dic 03 22:46:23 dmz openvpn[6443]: Thu Dec  3 22:46:23 2026 RADIUS-PLUGIN: Client config file was not written, overwriteccfiles is false
dic 03 22:46:23 dmz openvpn[6443]: .
dic 03 22:46:23 dmz openvpn[6439]: Thu Dec  3 22:46:23 2026 RADIUS-PLUGIN: FOREGROUND THREAD: Add user to map.
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 PLUGIN_CALL: POST /usr/lib/openvpn/radiusplugin.so/PLUGIN_AUTH_USER_PASS_VERIFY status=0
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 TLS: Username/Password authentication succeeded for username 'tecnico01'
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 TLS: tls_multi_process: initial untrusted session promoted to trusted
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, signature: RSA-SHA256, peer temporary key: 768 bits X25519MLKEM768, peer signing digest/type: rsa_pss_rsae_sha256 RSASSA-PSS, key agreement: X25519MLKEM768
dic 03 22:46:23 dmz openvpn[6439]: udp4:203.0.113.50:38293 [tecnico01] Peer Connection Initiated with [AF_INET]203.0.113.50:38293
dic 03 22:46:23 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 MULTI_sva: pool returned IPv4=10.8.0.2, IPv6=(Not enabled)
dic 03 22:46:23 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 PLUGIN_CALL: POST /usr/lib/openvpn/radiusplugin.so/PLUGIN_CLIENT_CONNECT status=0
dic 03 22:46:23 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 OPTIONS IMPORT: reading client specific options from: /tmp/openvpn_cc_69ef17940302ba0f2d3b4de2310968b3.tmp
dic 03 22:46:23 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 MULTI: Learn: 10.8.0.2 -> tecnico01/udp4:203.0.113.50:38293
dic 03 22:46:23 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 MULTI: primary virtual IP for tecnico01/udp4:203.0.113.50:38293: 10.8.0.2
dic 03 22:46:23 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 SENT CONTROL [tecnico01]: 'PUSH_REPLY,route 10.0.20.0 255.255.255.0,route-gateway 10.8.0.1,topology subnet,ping 10,ping-restart 120,ifconfig 10.8.0.2 255.255.255.0,peer-id 0,cipher AES-256-GCM,protocol-flags cc-exit tls-ekm dyn-tls-crypt,tun-mtu 1500' (status=1)
dic 03 22:46:24 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 Data Channel: cipher 'AES-256-GCM', peer-id: 0
dic 03 22:46:24 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 Timers: ping 10, ping-restart 240
dic 03 22:46:24 dmz openvpn[6439]: tecnico01/udp4:203.0.113.50:38293 Protocol options: protocol-flags cc-exit tls-ekm dyn-tls-crypt
```
Srv-radius:
```text
(3)     [preprocess] = ok
(3)     policy acct_unique {
(3)       update request {
(3)         &Tmp-String-9 := "ai:"
(3)       } # update request = noop
(3)       if (("%{hex:&Class}" =~ /^%{hex:&Tmp-String-9}/) &&      ("%{string:&Class}" =~ /^ai:([0-9a-f]{32})/i)) {
(3)         EXPAND %{hex:&Class}
(3)            --> 
(3)         EXPAND ^%{hex:&Tmp-String-9}
(3)            --> ^61693a
(3)       if (("%{hex:&Class}" =~ /^%{hex:&Tmp-String-9}/) &&      ("%{string:&Class}" =~ /^ai:([0-9a-f]{32})/i))  -> FALSE
(3)       else {
(3)         update request {
(3)           EXPAND %{md5:%{User-Name},%{Acct-Session-ID},%{%{NAS-IPv6-Address}:-%{NAS-IP-Address}},%{NAS-Identifier},%{NAS-Port-ID},%{NAS-Port}}
(3)              --> 1f9a92556e6100c7ba7b20ae2afc8ed6
(3)           &Acct-Unique-Session-Id := 1f9a92556e6100c7ba7b20ae2afc8ed6
(3)         } # update request = noop
(3)       } # else = noop
(3)       update request {
(3)         &Tmp-String-9 !* ANY
(3)       } # update request = noop
(3)     } # policy acct_unique = noop
(3) suffix: Checking for suffix after "@"
(3) suffix: No '@' in User-Name = "tecnico01", looking up realm NULL
(3) suffix: No such realm "NULL"
(3)     [suffix] = noop
(3)     [files] = noop
(3)   } # preacct = ok
(3) # Executing section accounting from file /etc/freeradius/3.0/sites-enabled/default
(3)   accounting {
(3) detail: EXPAND /var/log/freeradius/radacct/%{%{Packet-Src-IP-Address}:-%{Packet-Src-IPv6-Address}}/detail-%Y%m%d
(3) detail:    --> /var/log/freeradius/radacct/10.0.20.1/detail-20261204
(3) detail: /var/log/freeradius/radacct/%{%{Packet-Src-IP-Address}:-%{Packet-Src-IPv6-Address}}/detail-%Y%m%d expands to /var/log/freeradius/radacct/10.0.20.1/detail-20261204
(3) detail: EXPAND %t
(3) detail:    --> Fri Dec  4 16:28:38 2026
(3)     [detail] = ok
(3)     [exec] = noop
(3) attr_filter.accounting_response: EXPAND %{User-Name}
(3) attr_filter.accounting_response:    --> tecnico01
(3) attr_filter.accounting_response: Matched entry DEFAULT at line 12
(3)     [attr_filter.accounting_response] = updated
(3)   } # accounting = updated
(3) Sent Accounting-Response Id 253 from 10.0.20.40:1813 to 10.0.20.1:36117 length 20
(3) Finished request
(3) Cleaning up request packet ID 253 with timestamp +546 due to done
Waking up in 4.8 seconds.
(2) Cleaning up request packet ID 150 with timestamp +546 due to cleanup_delay was reached
Ready to process requests
```
## 3.2 Casos que deben fallar

| Prueba | Qué cambias | Lo que ves en el cliente | Lo que ves en el servidor |
| :--- | :--- | :--- | :--- |
| **Contraseña mala** | Usuario correcto, contraseña incorrecta | Recibe AUTH: Received control message: AUTH_FAILED y se cierra la conexión sin levantar tun0. | En dmz-vpn: Auth Username/Password verification failed for peer y en srv-radius llega Access-Request y responde Access-Reject. |
| **Usuario inexistente** | Un usuario que no está en authorize | Recibe AUTH: Received control message: AUTH_FAILED y se rechaza el acceso. | En dmz-vpn: Auth Username/Password verification failed for peer y en srv-radius llega Access-Request, no encuentra al usuario en authorize y responde Access-Reject. |
| **Sin contraseña** | Quita auth-user-pass de cliente.conf | No pide credenciales; la negociación falla y entra en bucle de reconexión. | En dmz-vpn: TLS Error: Auth Username/Password was not provided by peer y en srv-radius: no llega ninguna petición, porque OpenVPN corta antes de consultar a RADIUS. |
| **RADIUS caído** | sudo systemctl stop freeradius en srv-radius, y conecta con todo correcto | Tras pedir usuario y contraseña correctos, espera unos segundos y termina en AUTH_FAILED, sin levantar tun0. | En dmz-vpn: el plugin RADIUS intenta contactar con 10.0.20.40:1812, agota el tiempo de espera sin respuesta y deniega el acceso y en srv-radius: servicio parado, no procesa ni responde nada. |

## 3.3 Una sorpresa: ¿quién es quién?

OpenVPN permite la conexión aunque el certificado (tecnico01) y el usuario RADIUS (tecnico02) sean distintos porque valida ambas identidades de forma independiente sin comprobar que coincidan, lo que rompe la trazabilidad en los registros y debilita la seguridad si no se fuerza esa comprobación en el servidor.

Pasa porque OpenVPN valida el certificado TLS y las credenciales RADIUS como dos filtros independientes y, por defecto, concede el acceso en cuanto ambos son válidos por separado sin comprobar que pertenezcan a la misma persona.

# Parte 4 · Accounting: el registro de quién entró y cuándo

En srv-radius:
sudo ls /var/log/freeradius/radacct/10.0.20.1/
```text
[sudo: authenticate] Password:
total 12
drwx------ 2 freerad freerad 4096 Dec  4 16:28 .
drwx------ 3 freerad freerad 4096 Dec  4 16:28 ..
-rw------- 1 freerad freerad 1544 Dec  4 16:48 detail-20261204
```
sudo cat /var/log/freeradius/radacct/10.0.20.1/detail-20261204     # pon la fecha de hoy
```text
	Service-Type = Outbound-User
	Framed-Protocol = PPP
	Framed-IP-Address = 10.8.0.2
	Calling-Station-Id = "203.0.113.50"
	NAS-Identifier = "dmz"
	Acct-Status-Type = Start
	Acct-Session-Id = "D0399013197247C0AE062AEB07320A20"
	NAS-Port-Type = Virtual
	Event-Timestamp = "Dec  4 2026 16:28:38 UTC"
	Acct-Unique-Session-Id = "1f9a92556e6100c7ba7b20ae2afc8ed6"
	Timestamp = 1796401718

Fri Dec  4 16:48:19 2026
	User-Name = "tecnico01"
	NAS-IP-Address = 10.0.20.1
	NAS-Port = 1
	Service-Type = Outbound-User
	Framed-Protocol = PPP
	Framed-IP-Address = 10.8.0.2
	Calling-Station-Id = "203.0.113.50"
	NAS-Identifier = "dmz"
	Acct-Status-Type = Stop
	Acct-Input-Octets = 0
	Acct-Output-Octets = 0
	Acct-Session-Id = "D0399013197247C0AE062AEB07320A20"
	Acct-Session-Time = 1280
	Acct-Input-Gigawords = 0
	Acct-Output-Gigawords = 0
	NAS-Port-Type = Virtual
	Event-Timestamp = "Dec  4 2026 16:48:19 UTC"
	Acct-Unique-Session-Id = "1f9a92556e6100c7ba7b20ae2afc8ed6"
	Timestamp = 1796402899

Fri Dec  4 16:48:19 2026
	User-Name = "tecnico02"
	NAS-IP-Address = 10.0.20.1
	NAS-Port = 2
	Service-Type = Outbound-User
	Framed-Protocol = PPP
	Framed-IP-Address = 10.8.0.2
	Calling-Station-Id = "203.0.113.50"
	NAS-Identifier = "dmz"
	Acct-Status-Type = Start
	Acct-Session-Id = "9ECB1C9763EAE5758934293C025B7566"
	NAS-Port-Type = Virtual
	Event-Timestamp = "Dec  4 2026 16:48:19 UTC"
	Acct-Unique-Session-Id = "5a87bb7cdcb6ab414d97d39a82c674b3"
	Timestamp = 1796402899

```





























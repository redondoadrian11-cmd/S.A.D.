Práctica 2 (v2) · Pasarela de acceso con OpenVPN y Easy-RSA
-
# Parte 0 · La red del laboratorio

## 0.1 Adaptadores en VirtualBox

| Cliente |  |
| :--- | :--- |
| Adaptador 1 | NAT |
| Adaptador 2 | Red interna: net-ex |
| Adaptador 3 | Adaptador al anfitrión |
| Adaptador 4 | - |

| DMZ |  |
| :--- | :--- |
| Adaptador 1 | NAT |
| Adaptador 2 | Red interna: net-ex |
| Adaptador 3 | Red interna: net-lan |
| Adaptador 4 | Adaptador al anfitrión |

| Srv-ca |  |
| :--- | :--- |
| Adaptador 1 | NAT |
| Adaptador 2 | Red interna: net-lan |
| Adaptador 3 | Adaptador al anfitrión |
| Adaptador 4 | - |

| Srv-hmi |  |
| :--- | :--- |
| Adaptador 1 | NAT |
| Adaptador 2 | Red interna: net-lan |
| Adaptador 3 | Adaptador al anfitrión |
| Adaptador 4 | - |

## 0.2 Direcciones IP

Cliente:
-
```text
Interfaz         Estado         Dirección IP
enp0s3           UP             10.0.2.15/24
enp0s8           UP             203.0.113.50/24
enp0s9           UP             192.168.56.0/24
```
Comprobacion con:

ping -c 2 203.0.113.10

DMZ:
-
```text
Interfaz         Estado         Dirección IP
enp0s3           UP             10.0.2.15/24
enp0s8           UP             203.0.113.10/24
enp0s9           UP             10.0.20.1/24
enp0s10          UP             192.168.56.10/24
```
Comprobacion con:

ping -c 2 203.0.113.50

ping -c 2 10.0.20.20

ping -c 2 10.0.20.30

Srv-ca:
-
```text
Interfaz         Estado         Dirección IP
enp0s3           UP             10.0.2.15/24 
enp0s8           UP             10.0.20.30/24 
enp0s9           UP             192.168.56.20/24 
```
Comprobacion con:

ping -c 2 10.0.20.1

Srv-hmi:
-
```text
Interfaz         Estado         Dirección IP
enp0s3           UP             10.0.2.15/24 
enp0s8           UP             10.0.20.20/24 
enp0s9           UP             192.168.56.30/24 
```
Comprobacion con:

ping -c 2 10.0.20.1

## 0.3 Ruta de retorno en srv-hmi

En srv-hmi: sudo ip route add 10.8.0.0/24 via 10.0.20.1

## 0.4 Antes de montar nada: sin VPN no se llega

Ahora se desconectan los adaptadores al anfitrion de la DMZ, Srv-ca y Srv-hmi.

Hacemos un ping en Cliente y haga un error: ping -c 2 10.0.20.20

# Parte 1 · Montar la CA con Easy-RSA y emitir los certificados

## 1.1 Instalar Easy-RSA y preparar la PKI de la CA

En srv-ca:

sudo apt update

sudo apt install -y easy-rsa

make-cadir ~/easy-rsa-ca

cd ~/easy-rsa-ca

./easyrsa version
```text
srv-ca@srv-ca:~/easy-rsa-ca$ ./easyrsa version
EasyRSA Version Information
Version:     3.2.5
Generated:   Sat Dec 13 07:46:19 CST 2025
SSL Lib:     OpenSSL 3.5.5 27 Jan 2026 (Library: OpenSSL 3.5.5 27 Jan 2026)
Git Commit:  6dc6b9c606d43785064dd790f8df38655a6918ff
Source Repo: https://github.com/OpenVPN/easy-rsa
srv-ca@srv-ca:~/easy-rsa-ca$
```
Inicializa la PKI:

./easyrsa init-pki
```text
Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /home/srv-ca/easy-rsa-ca/pki

IMPORTANT: PKI algorithm is

Using Easy-RSA Auto-configured 'vars' file:
* /home/srv-ca/easy-rsa-ca/vars
```
## 1.2 Crear la CA

En srv-ca: ./easyrsa build-ca
Contraseña de la clave de la CA: 1234
Common Name: Torrent S.L. VPN CA

openssl x509 -in pki/ca.crt -noout -subject -dates -ext basicConstraints,keyUsage
```text
subject=CN=Torrent S.L. VPN CA
notBefore=Dec  2 16:38:40 2026 GMT
notAfter=Nov 29 16:38:40 2036 GMT
X509v3 Basic Constraints: 
    CA:TRUE
X509v3 Key Usage: 
    Certificate Sign, CRL Sign
```

find pki -maxdepth 2 | sort
```text
pki
pki/ca.crt
pki/certs_by_serial
pki/index.txt
pki/issued
pki/private
pki/private/ca.key
pki/reqs
pki/revoked
pki/revoked/certs_by_serial
pki/revoked/private_by_serial
pki/serial
pki/vars.example
```

## 1.3 Certificado de la pasarela (servidor)
Paso A · En DMZ:
-
sudo apt update

sudo apt install -y easy-rsa openvpn nftables

make-cadir ~/easy-rsa

cd ~/easy-rsa

./easyrsa init-pki
```text
Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /home/dmz/easy-rsa/pki

IMPORTANT: PKI algorithm is

Using Easy-RSA Auto-configured 'vars' file:
* /home/dmz/easy-rsa/vars
```
./easyrsa gen-req vpn-gw nopass
```text
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [vpn-gw]:vpn.torrent.local

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /home/dmz/easy-rsa/pki/reqs/vpn-gw.req
* key: /home/dmz/easy-rsa/pki/private/vpn-gw.key
```

Paso B · Llevar la petición a srv-ca
-
en DMZ
para sincronizar la hora: sudo timedatectl set-ntp true

scp ~/easy-rsa/pki/reqs/vpn-gw.req srv-ca@10.0.20.30:/tmp/

en srv-ca:
ls -l /tmp/vpn-gw.req
```text
-rw------- 1 srv-ca srv-ca 903 Dec  2 18:06 /tmp/vpn-gw.req
```
Paso C · En srv-ca: importar y firmar
-
cd ~/easy-rsa-ca
./easyrsa import-req /tmp/vpn-gw.req vpn-gw
```text
Using Easy-RSA 'vars' configuration:
* /home/srv-ca/easy-rsa-ca/vars

Notice
------
Request successfully imported with short-name: vpn-gw
This request is now ready to be signed.
```
./easyrsa --subject-alt-name="DNS:vpn.torrent.local,IP:203.0.113.10" sign-req server vpn-gw
```text
Using Easy-RSA 'vars' configuration:
* /home/srv-ca/easy-rsa-ca/vars
Please check over the details shown below for accuracy. Note that this request
has not been cryptographically verified. Please be sure it came from a trusted
source or that you have verified the request checksum with the sender.
You are about to sign the following certificate:

  Requested CN:     'vpn.torrent.local'
  Requested type:   'server'
  Valid for:        '825' days


subject=
    commonName                = vpn.torrent.local

            X509v3 Subject Alternative Name: 
                DNS:vpn.torrent.local,IP:203.0.113.10

Type the word 'yes' to continue, or any other input to abort.
  Confirm requested details: yes

Using configuration from /home/srv-ca/easy-rsa-ca/pki/b263116d/temp.00
Enter pass phrase for /home/srv-ca/easy-rsa-ca/pki/private/ca.key:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'vpn.torrent.local'
Certificate is to be certified until Mar  6 18:22:01 2029 GMT (825 days)

Write out database with 1 new entries
Database updated

WARNING
=======
INCOMPLETE Inline file created:
* /home/srv-ca/easy-rsa-ca/pki/inline/vpn-gw.inline

Notice
------
Certificate created at:
* /home/srv-ca/easy-rsa-ca/pki/issued/vpn-gw.crt
```

Verificamos con:
openssl verify -CAfile pki/ca.crt pki/issued/vpn-gw.crt
```text
pki/issued/vpn-gw.crt: OK
```
openssl x509 -in pki/issued/vpn-gw.crt -noout -ext extendedKeyUsage,subjectAltName
```text
X509v3 Subject Alternative Name: 
    DNS:vpn.torrent.local, IP Address:203.0.113.10
```
cat x509-types/server
```text
# X509 extensions for a server

basicConstraints = CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer:always
extendedKeyUsage = serverAuth
keyUsage = digitalSignature,keyEncipherment
```

## 1.4 Certificado del cliente (el técnico)

Paso A · En el cliente: generar clave y petición.
-

sudo apt update

sudo apt install -y easy-rsa openvpn

make-cadir ~/easy-rsa

cd ~/easy-rsa

./easyrsa init-pki
```text
Notice
------
'init-pki' complete; you may now create a CA or requests.

Your newly created PKI dir is:
* /home/cliente/easy-rsa/pki

IMPORTANT: PKI algorithm is

Using Easy-RSA Auto-configured 'vars' file:
* /home/cliente/easy-rsa/vars
```

./easyrsa gen-req tecnico01 nopass
```text
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Common Name (eg: your user, host, or server name) [tecnico01]:tecnico01

Notice
------
Private-Key and Public-Certificate-Request files created.
Your files are:
* req: /home/cliente/easy-rsa/pki/reqs/tecnico01.req
* key: /home/cliente/easy-rsa/pki/private/tecnico01.key
```
(En una empresa real, la clave del técnico llevaría contraseña. Aquí usamos nopass para que la práctica no te pida la contraseña en cada conexión.)

Paso B · Llevar la petición a srv-ca. Igual que en 1.3.
-
Copia tecnico01.req a dmz-vpn: scp ~/easy-rsa/pki/reqs/tecnico01.req dmz@203.0.113.10:/tmp/
```text
The authenticity of host '203.0.113.10 (203.0.113.10)' can't be established.
ED25519 key fingerprint is: SHA256:MtXXKN0LaQplo3u6RWgE44SVg0zOMo1RNY5bCzHK53U
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '203.0.113.10' (ED25519) to the list of known hosts.
dmz@203.0.113.10's password:
tecnico01.req                                                         100%  891   284.8KB/s   00:00
```
Desde dmz reenvía tecnico01.req hacia srv-ca por net-lan: scp /tmp/tecnico01.req srv-ca@10.0.20.30:/tmp/
```text
srv-ca@10.0.20.30's password:
tecnico01.req
```
cd ~/easy-rsa-ca

./easyrsa import-req /tmp/tecnico01.req tecnico01
```text
Using Easy-RSA 'vars' configuration:
* /home/srv-ca/easy-rsa-ca/vars

Notice
------
Request successfully imported with short-name: tecnico01
This request is now ready to be signed.
```
./easyrsa sign-req client tecnico01
```text
Using Easy-RSA 'vars' configuration:
* /home/srv-ca/easy-rsa-ca/vars
Please check over the details shown below for accuracy. Note that this request
has not been cryptographically verified. Please be sure it came from a trusted
source or that you have verified the request checksum with the sender.
You are about to sign the following certificate:

  Requested CN:     'tecnico01'
  Requested type:   'client'
  Valid for:        '825' days


subject=
    commonName                = tecnico01

Type the word 'yes' to continue, or any other input to abort.
  Confirm requested details: yes

Using configuration from /home/srv-ca/easy-rsa-ca/pki/6ac578f7/temp.00
Enter pass phrase for /home/srv-ca/easy-rsa-ca/pki/private/ca.key:
Check that the request matches the signature
Signature ok
The Subject's Distinguished Name is as follows
commonName            :ASN.1 12:'tecnico01'
Certificate is to be certified until Mar  7 12:27:05 2029 GMT (825 days)

Write out database with 1 new entries
Database updated

WARNING
=======
INCOMPLETE Inline file created:
* /home/srv-ca/easy-rsa-ca/pki/inline/tecnico01.inline

Notice
------
Certificate created at:
* /home/srv-ca/easy-rsa-ca/pki/issued/tecnico01.crt
```
openssl verify -CAfile pki/ca.crt pki/issued/tecnico01.crt
```text
pki/issued/tecnico01.crt: OK
```
openssl x509 -in pki/issued/tecnico01.crt -noout -ext extendedKeyUsage

cat pki/index.txt
```text
V	290306182201Z		051C08F0278EBBA1AB9DA1C21C33E42D	unknown	/CN=vpn.torrent.local
V	290307122705Z		2C2D06E63AEEF461DF99A632095DF2E5	unknown	/CN=tecnico01
```
COMPROBACIONES
-

openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/vpn-gw.crt ; la pasarela como cliente: falla
```text
CN=vpn.torrent.local
error 26 at 0 depth lookup: unsuitable certificate purpose
error pki/issued/vpn-gw.crt: verification failed
```

openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/tecnico01.crt ; el técnico como servidor: falla

```text
CN=tecnico01
error 26 at 0 depth lookup: unsuitable certificate purpose
error pki/issued/tecnico01.crt: verification failed
```

openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/vpn-gw.crt ; la pasarela como servidor: OK  
```text
pki/issued/vpn-gw.crt: OK
```

openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/tecnico01.crt ; el técnico como cliente: OK
```text
pki/issued/tecnico01.crt: OK
srv-ca@srv-ca:~/easy-rsa-ca$
 ```
## 1.5 Lista de revocación (CRL) inicial

./easyrsa gen-crl
```text
Using Easy-RSA 'vars' configuration:
* /home/srv-ca/easy-rsa-ca/vars
Using configuration from /home/srv-ca/easy-rsa-ca/pki/d2c9201a/temp.00
Enter pass phrase for /home/srv-ca/easy-rsa-ca/pki/private/ca.key:

Notice
------
An updated CRL DER copy has been created:
* /home/srv-ca/easy-rsa-ca/pki/crl.der

An updated CRL has been created:
* /home/srv-ca/easy-rsa-ca/pki/crl.pem

IMPORTANT: When the CRL expires, an OpenVPN Server which uses a
CRL will reject ALL new connections, until the CRL is replaced.
```

openssl crl -in pki/crl.pem -noout -nextupdate
```text
nextUpdate=Jun  1 12:46:44 2027 GMT
```

## 1.6 Qué se copia a cada máquina

| Máquina | Recibe (de `srv-ca`) | Se queda en la máquina | Nota |
| :--- | :--- | :--- | :--- |
| **dmz-vpn** | `pki/ca.crt`, `pki/issued/vpn-gw.crt`, `pki/crl.pem` | `vpn-gw.key` (la generó ella) | `ca.crt` y `crl.pem` son públicos |
| **Cliente** | `pki/ca.crt`, `pki/issued/tecnico01.crt` | `tecnico01.key` (lo generó él) | La clave es privada |
| **srv-ca** | Las peticiones `vpn-gw.req` y `tecnico01.req` | `ca.key` | `ca.key` no sale nunca |
| **Nadie** | `ca.key`, `vpn-gw.key`, `tecnico01.key` | | Cada clave privada se queda donde se generó |

# Parte 2 · La pasarela dmz-vpn

## 2.1 Instalar OpenVPN y activar el reenvío

En la DMZ:

sudo apt update

sudo apt install -y openvpn nftables

openvpn --version | head -1

Y luego activa el reenvío de paquetes entre interfaces:

echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf

sudo sysctl --system

sysctl net.ipv4.ip_forward
```text
net.ipv4.ip_forward = 1
```
## 2.2 Colocar los ficheros

Si no estan los archivos desde la srv-ca: scp pki/ca.crt pki/issued/vpn-gw.crt pki/crl.pem dmz@10.0.20.1:~/

sudo mkdir -p /etc/openvpn/server

sudo cp ca.crt vpn-gw.crt crl.pem /etc/openvpn/server/

sudo cp ~/easy-rsa/pki/private/vpn-gw.key /etc/openvpn/server/

sudo chmod 600 /etc/openvpn/server/vpn-gw.key

sudo chmod 644 /etc/openvpn/server/crl.pem

## 2.3 Clave de protección del canal de control

cd /etc/openvpn/server

sudo openvpn --genkey secret ta.key

sudo chmod 600 ta.key

## 2.4 Configuración del servidor

cat <<'EOF' | sudo tee /etc/openvpn/server/server.conf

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

EOF

Comprobamos: ls -la /etc/openvpn/server/
```text
total 36
drwxr-xr-x 2 root root 4096 Dec  3 13:50 .
drwxr-xr-x 4 root root 4096 Dec  2 16:56 ..
-rw------- 1 root root 1237 Dec  3 13:22 ca.crt
-rw-r--r-- 1 root root  670 Dec  3 13:22 crl.pem
-rw-r--r-- 1 root root  350 Dec  3 13:50 server.conf
-rw------- 1 root root  636 Dec  3 13:31 ta.key
-rw------- 1 root root 4733 Dec  3 13:22 vpn-gw.crt
-rw------- 1 root root 1704 Dec  3 13:23 vpn-gw.key
```

## 2.5 Arrancar y comprobar

sudo systemctl enable --now openvpn-server@server
```text
Created symlink '/etc/systemd/system/multi-user.target.wants/openvpn-server@server.service' → '/usr/lib/systemd/system/openvpn-server@.service'.
```
systemctl status openvpn-server@server --no-pager
```text
● openvpn-server@server.service - OpenVPN service for server
     Loaded: loaded (/usr/lib/systemd/system/openvpn-server@.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-03 13:57:23 UTC; 2min 2s ago
 Invocation: dbe52db27dc5483bb732b03424bb1a5b
       Docs: man:openvpn(8)
             https://openvpn.net/community/resources/reference-manual-for-openvpn-2-7/
             https://community.openvpn.net/openvpn/wiki/HOWTO
   Main PID: 4051 (openvpn)
     Status: "Initialization Sequence Completed"
      Tasks: 1 (limit: 1883)
     Memory: 1.7M (peak: 2M)
        CPU: 52ms
     CGroup: /system.slice/system-openvpn\x2dserver.slice/openvpn-server@server.service
             └─4051 /usr/sbin/openvpn --status /run/openvpn-server/status-server.log --status-version 2 --suppress-timestamps --config server.conf

dic 03 13:57:23 dmz openvpn[4051]: Socket Buffers: R=[212992->212992] S=[212992->212992]
dic 03 13:57:23 dmz openvpn[4051]: UDPv4 link local (bound): [AF_INET][undef]:1194
dic 03 13:57:23 dmz openvpn[4051]: UDPv4 link remote: [AF_UNSPEC]
dic 03 13:57:23 dmz openvpn[4051]: UID set to nobody
dic 03 13:57:23 dmz openvpn[4051]: GID set to nogroup
dic 03 13:57:23 dmz openvpn[4051]: Capabilities retained: CAP_NET_ADMIN
dic 03 13:57:23 dmz openvpn[4051]: MULTI: multi_init called, r=256 v=256
dic 03 13:57:23 dmz openvpn[4051]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
dic 03 13:57:23 dmz openvpn[4051]: MULTI IO: MULTI_IO INIT maxclients=1024 maxevents=1029
dic 03 13:57:23 dmz openvpn[4051]: Initialization Sequence Completed
```
ip -br a show tun0
```text
tun0             UNKNOWN        10.8.0.1/24 fe80::9d:f7c6:af2a:a9b/64
```
sudo ss -ulpn | grep 1194
```text
UNCONN 0      0            0.0.0.0:1194       0.0.0.0:*    users:(("openvpn",pid=4051,fd=5))
```
sudo journalctl -u openvpn-server@server -n 20 --no-pager
```text
dic 03 13:57:23 dmz openvpn[4051]: net_route_v4_best_gw query: dst 0.0.0.0
dic 03 13:57:23 dmz openvpn[4051]: net_route_v4_best_gw result: via 10.0.2.2 dev enp0s3
dic 03 13:57:23 dmz openvpn[4051]: CRL: loaded 1 CRLs from file crl.pem
dic 03 13:57:23 dmz openvpn[4051]: net_iface_new: add tun0 type ovpn
dic 03 13:57:23 dmz openvpn[4051]: DCO device tun0 opened
dic 03 13:57:23 dmz openvpn[4051]: ovpn-dco device [tun0] opened
dic 03 13:57:23 dmz openvpn[4051]: net_iface_mtu_set: mtu 1500 for tun0
dic 03 13:57:23 dmz openvpn[4051]: net_iface_up: set tun0 up
dic 03 13:57:23 dmz openvpn[4051]: net_addr_v4_add: 10.8.0.1/24 dev tun0
dic 03 13:57:23 dmz openvpn[4051]: Could not determine IPv4/IPv6 protocol. Using AF_INET
dic 03 13:57:23 dmz openvpn[4051]: Socket Buffers: R=[212992->212992] S=[212992->212992]
dic 03 13:57:23 dmz openvpn[4051]: UDPv4 link local (bound): [AF_INET][undef]:1194
dic 03 13:57:23 dmz openvpn[4051]: UDPv4 link remote: [AF_UNSPEC]
dic 03 13:57:23 dmz openvpn[4051]: UID set to nobody
dic 03 13:57:23 dmz openvpn[4051]: GID set to nogroup
dic 03 13:57:23 dmz openvpn[4051]: Capabilities retained: CAP_NET_ADMIN
dic 03 13:57:23 dmz openvpn[4051]: MULTI: multi_init called, r=256 v=256
dic 03 13:57:23 dmz openvpn[4051]: IFCONFIG POOL IPv4: base=10.8.0.2 size=253
dic 03 13:57:23 dmz openvpn[4051]: MULTI IO: MULTI_IO INIT maxclients=1024 maxevents=1029
dic 03 13:57:23 dmz openvpn[4051]: Initialization Sequence Completed
```
## Parte 3 · Cortafuegos mínimo en la pasarela

Primero comprobamos con ip -br a
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             10.0.2.15/24 metric 1024 fd17:625c:f037:2:a00:27ff:fea6:2d4f/64 fe80::a00:27ff:fea6:2d4f/64
enp0s8           UP             203.0.113.10/24 fe80::a00:27ff:fef0:3061/64
enp0s9           UP             10.0.20.1/24 fe80::a00:27ff:fe91:fe30/64
tun0             UNKNOWN        10.8.0.1/24 fe80::9d:f7c6:af2a:a9b/64
```
sudo nano /etc/nftables.conf:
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
	}
	chain forward {
		type filter hook forward priority 0; policy drop;
		ct state established, related accept
		iifname $VPN oifname $LAN ip daddr $HMI tcp dport 22 accept
		iifname $VPN oifname $LAN ip daddr $HMI icmp type echo-request accept
	}
}
```
Para guardar Crt + O y luego Crt + X

sudo nft -c -f /etc/nftables.conf

sudo nft -f /etc/nftables.conf

sudo systemctl enable --now nftables
```text
Created symlink '/etc/systemd/system/sysinit.target.wants/nftables.service' → '/usr/lib/systemd/system/nftables.service'.
```
sudo nft list ruleset
```text
table inet filter {
	chain input {
		type filter hook input priority filter; policy drop;
		ct state established,related accept
		iif "lo" accept
		iifname "enp0s8" udp dport 1194 accept
		iifname { "enp0s3", "enp0s9" } tcp dport 22 accept
		iifname "tun0" icmp type echo-request accept
	}

	chain forward {
		type filter hook forward priority filter; policy drop;
		ct state established,related accept
		iifname "tun0" oifname "enp0s9" ip daddr 10.0.20.20 tcp dport 22 accept
		iifname "tun0" oifname "enp0s9" ip daddr 10.0.20.20 icmp type echo-request accept
	}
}
```

# Parte 4 · El cliente

## 4.1 Colocar los ficheros

En el cliente:
mkdir -p ~/vpn-torrent && cd ~/vpn-torrent

cp ~/easy-rsa/pki/private/tecnico01.key .

desde la srv-ca: scp pki/ca.crt pki/issued/tecnico01.crt dmz@10.0.20.1:~/
desde la dmz: sudo scp /etc/openvpn/server/ta.key cliente@203.0.113.50:~/vpn-torrent/

En el cliente:
ls -la ~/vpn-torrent/
chmod 600 ~/vpn-torrent/tecnico01.key ~/vpn-torrent/ta.key

## 4.2 Configuración del cliente

cd ~/vpn-torrent
nano cliente.conf
```text
client
dev tun
proto udp
remote 203.0.113.10 1194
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
Para guardar Crt + O y luego Crt + X

## 4.3 Conectar

En la DMZ:
sudo cp /etc/openvpn/server/ta.key ~/ta.key 
sudo chown dmz:dmz ~/ta.key 
scp ~/ta.key cliente@203.0.113.50:~/vpn-torrent/

En el cliente: 
cd ~/vpn-torrent
sudo openvpn --config cliente.conf
```text
2026-12-03 16:33:53 DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted across restarts.
2026-12-03 16:33:53 Note: --cipher is not set. OpenVPN versions before 2.5 defaulted to BF-CBC as fallback when cipher negotiation failed in this case. If you need this fallback please add '--data-ciphers-fallback BF-CBC' to your configuration and/or add BF-CBC to --data-ciphers. E.g. --data-ciphers AES-256-GCM:AES-128-GCM:BF-CBC
2026-12-03 16:33:53 OpenVPN 2.7.0 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] [DCO]
2026-12-03 16:33:53 library versions: OpenSSL 3.5.5 27 Jan 2026, LZO 2.10
2026-12-03 16:33:53 DCO version: 7.0.0-44-generic #44-Ubuntu SMP PREEMPT_DYNAMIC Fri Nov  6 02:38:04 UTC 2026
2026-12-03 16:33:53 TCP/UDP: Preserving recently used remote address: [AF_INET]203.0.113.10:1194
2026-12-03 16:33:53 Socket Buffers: R=[212992->212992] S=[212992->212992]
2026-12-03 16:33:53 UDPv4 link local: (not bound)
2026-12-03 16:33:53 UDPv4 link remote: [AF_INET]203.0.113.10:1194
2026-12-03 16:33:53 TLS: Initial packet from [AF_INET]203.0.113.10:1194, sid=1ae3ae58 e84569dd
2026-12-03 16:33:53 VERIFY OK: depth=1, CN=Torrent S.L. VPN CA
2026-12-03 16:33:53 VERIFY KU OK
2026-12-03 16:33:53 Validating certificate extended key usage
2026-12-03 16:33:53 ++ Certificate has EKU (str) TLS Web Server Authentication, expects TLS Web Server Authentication
2026-12-03 16:33:53 VERIFY EKU OK
2026-12-03 16:33:53 VERIFY OK: depth=0, CN=vpn.torrent.local
2026-12-03 16:33:53 Control Channel: TLSv1.3, cipher TLSv1.3 TLS_AES_256_GCM_SHA384, peer certificate: 2048 bits RSA, signature: RSA-SHA256, peer signing digest/type: rsa_pss_rsae_sha256 RSASSA-PSS, key agreement: X25519MLKEM768
2026-12-03 16:33:53 [vpn.torrent.local] Peer Connection Initiated with [AF_INET]203.0.113.10:1194
2026-12-03 16:33:53 TLS: move_session: dest=TM_ACTIVE src=TM_INITIAL reinit_src=1
2026-12-03 16:33:53 TLS: tls_multi_process: initial untrusted session promoted to trusted
2026-12-03 16:33:53 PUSH: Received control message: 'PUSH_REPLY,route 10.0.20.0 255.255.255.0,route-gateway 10.8.0.1,topology subnet,ping 10,ping-restart 120,ifconfig 10.8.0.2 255.255.255.0,peer-id 0,cipher AES-256-GCM,protocol-flags cc-exit tls-ekm dyn-tls-crypt,tun-mtu 1500'
2026-12-03 16:33:53 OPTIONS IMPORT: --ifconfig/up options modified
2026-12-03 16:33:53 OPTIONS IMPORT: route options modified
2026-12-03 16:33:53 OPTIONS IMPORT: route-related options modified
2026-12-03 16:33:53 OPTIONS IMPORT: tun-mtu set to 1500
2026-12-03 16:33:53 net_route_v4_best_gw query: dst 0.0.0.0
2026-12-03 16:33:53 net_route_v4_best_gw result: via 10.0.2.2 dev enp0s3
2026-12-03 16:33:53 net_route_v4_best_gw query: dst 203.0.113.10
2026-12-03 16:33:53 net_route_v4_best_gw result: via 0.0.0.0 dev enp0s8
2026-12-03 16:33:53 net_iface_new: add tun0 type ovpn
2026-12-03 16:33:53 DCO device tun0 opened
2026-12-03 16:33:53 ovpn-dco device [tun0] opened
2026-12-03 16:33:53 net_iface_mtu_set: mtu 1500 for tun0
2026-12-03 16:33:53 net_iface_up: set tun0 up
2026-12-03 16:33:53 net_addr_v4_add: 10.8.0.2/24 dev tun0
2026-12-03 16:33:53 net_route_v4_add: 10.0.20.0/24 via 10.8.0.1 dev [NULL] table 0 metric 200
2026-12-03 16:33:53 Initialization Sequence Completed
2026-12-03 16:33:53 Data Channel: cipher 'AES-256-GCM', peer-id: 0
2026-12-03 16:33:53 Timers: ping 10, ping-restart 120
2026-12-03 16:33:53 Protocol options: protocol-flags cc-exit tls-ekm dyn-tls-crypt
```
ip -br a show tun0
```text
tun0             UP             10.8.0.2/24 fe80::99df:ba4c:2e50:fa3c/64
```
ip route show | grep 10.0.20.0
```text
10.0.20.0/24 via 10.8.0.1 dev tun0 metric 200
```
ping -c 3 10.0.20.20
```text
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=7.18 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=63 time=6.79 ms
64 bytes from 10.0.20.20: icmp_seq=3 ttl=63 time=7.25 ms

--- 10.0.20.20 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1998ms
rtt min/avg/max/mdev = 6.788/7.072/7.246/0.202 ms
```

# Parte 5 · Comprobar que funciona

En una segunda terminal del cliente:

ip -br a show tun0
```text
tun0             UP             10.8.0.2/24 fe80::99df:ba4c:2e50:fa3c/64
```

ip route
```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
10.0.20.0/24 via 10.8.0.1 dev tun0 metric 200
10.8.0.0/24 dev tun0 proto kernel scope link src 10.8.0.2
10.239.3.7 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.239.3.8 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
192.168.56.0/24 dev enp0s9 proto kernel scope link src 192.168.56.0
203.0.113.0/24 dev enp0s8 proto kernel scope link src 203.0.113.50
```

ping -c 2 10.8.0.1
```text
PING 10.8.0.1 (10.8.0.1) 56(84) bytes of data.
64 bytes from 10.8.0.1: icmp_seq=1 ttl=64 time=3.74 ms
64 bytes from 10.8.0.1: icmp_seq=2 ttl=64 time=4.58 ms

--- 10.8.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 3.740/4.161/4.582/0.421 ms
cliente@cliente:~$
```
ping -c 2 10.0.20.20
```text
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=6.42 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=63 time=9.95 ms

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 6.415/8.183/9.952/1.768 ms
```

ssh srv-hmi@10.0.20.20
```text
srv-hmi@10.0.20.20's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of jue 03 dic 2026 16:56:57 UTC

  System load:  0.02               Processes:               108
  Usage of /:   45.2% of 11.21GB   Users logged in:         1
  Memory usage: 16%                IPv4 address for enp0s8: 10.0.20.20
  Swap usage:   0%

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

El mantenimiento de seguridad expandido para Applications está desactivado

Se pueden aplicar 83 actualizaciones de forma inmediata.
12 de estas son actualizaciones de seguridad estándares.
Para ver estas actualizaciones adicionales, ejecute: apt list --upgradable

Active ESM Apps para recibir futuras actualizaciones de seguridad adicionales.
Vea https://ubuntu.com/esm o ejecute «sudo pro status»


Last login: Wed Dec  2 15:03:00 2026 from 192.168.56.1
srv-hmi@srv-hmi:~$ exit
logout
Connection to 10.0.20.20 closed.
cliente@cliente:~$
```
# Parte 6 · Pruebas de ataque y defensa

## 6.1 La ruta no es un control de acceso

ping -c 2 10.0.20.30 ; srv-ca, debe fallar
```text
PING 10.0.20.30 (10.0.20.30) 56(84) bytes of data.

--- 10.0.20.30 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1010ms
```
nmap -Pn -p 22 10.0.20.30 ; srv-ca, debe salir filtered
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 17:03 +0000
Nmap scan report for 10.0.20.30
Host is up.

PORT   STATE    SERVICE
22/tcp filtered ssh

Nmap done: 1 IP address (1 host up) scanned in 2.65 seconds
```
nmap -Pn -p 22 10.0.20.20 ; srv-hmi, debe salir open
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-03 17:03 +0000
Nmap scan report for 10.0.20.20
Host is up (0.000052s latency).

PORT   STATE SERVICE
22/tcp open  ssh

Nmap done: 1 IP address (1 host up) scanned in 0.62 seconds
```
## 6.2 Qué ve un atacante en el cable

desde la dmz: sudo tcpdump -i IFACE_EXTERNA -n udp port 1194 -c 20
```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp0s8, link-type EN10MB (Ethernet), snapshot length 262144 bytes
17:06:11.800904 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:06:21.197821 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:06:22.050472 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:06:31.438322 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:06:32.275078 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:06:41.680388 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:06:42.519221 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:06:51.918955 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:06:52.756244 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:07:02.158136 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:07:02.995199 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:07:12.397991 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:07:13.236161 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:07:22.638047 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:07:23.476462 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:07:32.890830 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:07:33.717982 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
17:07:43.119218 IP 203.0.113.50.32908 > 203.0.113.10.1194: UDP, length 40
17:07:43.955200 IP 203.0.113.10.1194 > 203.0.113.50.32908: UDP, length 40
^C
19 packets captured
19 packets received by filter
0 packets dropped by kernel
```
sudo tcpdump -i tun0 -n -c 20
```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on tun0, link-type RAW (Raw IP), snapshot length 262144 bytes
```
Ahora desde el cliente: ping -c 5 10.0.20.20
```text
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=5.70 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=63 time=7.46 ms
64 bytes from 10.0.20.20: icmp_seq=3 ttl=63 time=9.87 ms
64 bytes from 10.0.20.20: icmp_seq=4 ttl=63 time=47.2 ms
64 bytes from 10.0.20.20: icmp_seq=5 ttl=63 time=52.0 ms

--- 10.0.20.20 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 3998ms
rtt min/avg/max/mdev = 5.698/24.445/51.952/20.632 ms
```
Y en el listen de la dmz aparece: 
```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on tun0, link-type RAW (Raw IP), snapshot length 262144 bytes
17:11:53.824277 IP 10.8.0.2 > 10.0.20.20: ICMP echo request, id 3275, seq 1, length 64
17:11:53.826556 IP 10.0.20.20 > 10.8.0.2: ICMP echo reply, id 3275, seq 1, length 64
17:11:54.906114 IP 10.8.0.2 > 10.0.20.20: ICMP echo request, id 3275, seq 2, length 64
17:11:54.910265 IP 10.0.20.20 > 10.8.0.2: ICMP echo reply, id 3275, seq 2, length 64
17:11:55.992090 IP 10.8.0.2 > 10.0.20.20: ICMP echo request, id 3275, seq 3, length 64
17:11:55.996483 IP 10.0.20.20 > 10.8.0.2: ICMP echo reply, id 3275, seq 3, length 64
17:11:57.079087 IP 10.8.0.2 > 10.0.20.20: ICMP echo request, id 3275, seq 4, length 64
17:11:57.113295 IP 10.0.20.20 > 10.8.0.2: ICMP echo reply, id 3275, seq 4, length 64
17:11:58.163646 IP 10.8.0.2 > 10.0.20.20: ICMP echo request, id 3275, seq 5, length 64
17:11:58.195727 IP 10.0.20.20 > 10.8.0.2: ICMP echo reply, id 3275, seq 5, length 64
```
# Parte 7 · Preguntas de reflexión
Responde con tus palabras, en 3 o 4 líneas cada una:

1. Un atacante roba tecnico01.key. ¿Qué puede hacer y qué le falta para entrar?

Con la clave privada sola no puede entrar: le falta el certificado firmado (tecnico01.crt), la clave estática ta.key (tls-crypt) y la dirección/puerto de la pasarela. Además, en cuanto se revoque el certificado y se actualice crl.pem, queda bloqueado.

2. ¿Por qué ca.key no sale nunca de srv-ca? ¿Qué podría hacer alguien que la robara?

Es la clave raíz que firma todos los certificados de la PKI. Si alguien la robara, podría emitir certificados válidos para suplantar al servidor o crear clientes falsos con acceso autorizado.

3. ¿Qué ocurre si la CRL caduca y nadie la renueva?

Si crl.pem caduca, OpenVPN deja de aceptar conexiones de clientes porque no puede verificar si sus certificados siguen vigentes o han sido revocados, hasta que se genere y copie una nueva CRL.

4. La ruta del túnel anunciaba toda la LAN. ¿Por qué eso no era un problema? ¿Qué lo habría convertido en uno?

No supone un problema porque el filtrado real lo hace nftables en dmz-vpn con política drop en forward, permitiendo solo llegar al HMI (10.0.20.20). Habría sido un riesgo si forward estuviera abierto a toda la red 10.0.20.0/24.

5. Si cae la propia pasarela, ¿qué consigue el atacante y qué lo frena? Relaciona la respuesta con la DMZ y con los flujos que definiste en la Práctica 1.

Si cae la pasarela, se corta el acceso remoto pero el atacante no puede saltar libremente a la LAN interna gracias al aislamiento de la DMZ y a las reglas estrictas de nftables de la Práctica 1. Además, al estar ca.key en srv-ca, tampoco puede falsificar nuevos certificados.

6. Si firmaras el certificado del técnico con sign-req server en lugar de sign-req client, ¿qué podría hacer ese técnico que ahora no puede? ¿Qué mecanismo de OpenVPN lo impediría?

El certificado tendría atributo EKU de servidor TLS en lugar de cliente, por lo que podría hacerse pasar por un servidor VPN ante otros clientes. OpenVPN lo bloquea mediante la verificación de EKU (remote-cert-tls server en el cliente y remote-cert-tls client en el servidor).

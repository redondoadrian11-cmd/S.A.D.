# Práctica 4 · Cortafuegos con nftables, a mano

## Antes de empezar

1. Haz un snapshot de dmz-vpn, srv-hmi y cliente.

2. En dmz-vpn, guarda lo que hay ahora:

sudo cp /etc/nftables.conf ~/nftables.conf.p2

sudo nft list ruleset > ~/ruleset-p2.nft

ls -l ~/nftables.conf.p2 ~/ruleset-p2.nft
```text
-rwxr-xr-x 1 root root 712 Dec 15 17:18 /home/dmz/nftables.conf.p2
-rw-rw-r-- 1 dmz  dmz  705 Dec 15 17:19 /home/dmz/ruleset-p2.nft
```

3. En dmz-vpn comprueba que reenvía tráfico:

sysctl net.ipv4.ip_forward debe dar 1.
```text
net.ipv4.ip_forward = 1
```

4. En srv-hmi comprueba qué escucha:
ss -tlnp
```text
State       Recv-Q      Send-Q           Local Address:Port           Peer Address:Port     Process
LISTEN      0           4096             127.0.0.53%lo:53                  0.0.0.0:*
LISTEN      0           4096                   0.0.0.0:22                  0.0.0.0:*
LISTEN      0           4096                127.0.0.54:53                  0.0.0.0:*
LISTEN      0           4096                      [::]:22                     [::]:*
```

Si no hay nada en el puerto 8080, levanta un servicio de prueba:

python3 -m http.server 8080 --bind 10.0.20.20
```text
Serving HTTP on 10.0.20.20 port 8080 (http://10.0.20.20:8080/) ...

```

(déjalo en una terminal aparte).

5. En cliente, añade la ruta hacia la LAN a través de dmz-vpn (no es permanente):

sudo ip route add 10.0.20.0/24 via 203.0.113.10


6. Prueba que, sin cortafuegos propio, el cliente llega:

curl -m 5 http://10.0.20.20:8080/ 
```text
<!DOCTYPE HTML>
<html lang="en">
<head>
<meta charset="utf-8">
<style type="text/css">
:root {
color-scheme: light dark;
}
</style>
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href=".bash_history">.bash_history</a></li>
<li><a href=".bash_logout">.bash_logout</a></li>
<li><a href=".bashrc">.bashrc</a></li>
<li><a href=".cache/">.cache/</a></li>
<li><a href=".profile">.profile</a></li>
<li><a href=".ssh/">.ssh/</a></li>
</ul>
<hr>
</body>
</html>
```

debe responder. Si no responde, resuélvelo antes de seguir.

## Parte A · Cortafuegos del propio equipo (cadena input)

Protegemos a dmz-vpn: ¿quién puede hablar con ella?

### A.1 Tabla de reglas (antes de escribir comandos)

| # |	Origen	| Protocolo / puerto	| Acción	| Motivo |
| --- | --- | --- | --- | --- |
| 1 | cualquiera ya aceptadas | estado established,related | accept | Que vuelvan las respuestas |
| 2 | interfaz de gestión enp0s3 | cualquiera | accept | Para no quedarnos sin acceso |
| 3 | cliente | tcp / 22 | accept | Permitir acceso SSH solo desde el cliente |
| 4 | cualquiera | icmp (echo-request) | accept | Permitir ping para diagnóstico |
| 5 | cualquiera | udp / 1194 (OpenVPN | accept | No romper la VPN de la Práctica 2 |

### A.2 Escribirlas

Crear la tabla y la cadena input
-
sudo nft flush ruleset
sudo nft add table inet practica
sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'

Añadir las 5 reglas de la tabla A.1
-
sudo nft add rule inet practica input ct state established,related accept
sudo nft add rule inet practica input iifname "enp0s10" accept
sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept
sudo nft add rule inet practica input icmp type echo-request accept
sudo nft add rule inet practica input udp dport 1194 accept

Cambiar la política a drop y verificar
-
sudo nft add chain inet practica input '{ policy drop ; }'
sudo nft -a list ruleset
```text
table inet practica { # handle 4
        chain input { # handle 1
                type filter hook input priority filter; policy drop;
                ct state established,related accept # handle 2
                iifname "enp0s10" accept # handle 3
                ip saddr 203.0.113.50 tcp dport 22 accept # handle 4
                icmp type echo-request accept # handle 5
                udp dport 1194 accept # handle 6
        }
}
```
¿Qué habría pasado si hubieras puesto policy drop antes de la regla 2?

Me expulsaría del SSH

### A.3 Comprobar desde cliente

desde cliente:
ping -c 2 203.0.113.10
```text
PING 203.0.113.10 (203.0.113.10) 56(84) bytes of data.
64 bytes from 203.0.113.10: icmp_seq=1 ttl=64 time=1.07 ms
64 bytes from 203.0.113.10: icmp_seq=2 ttl=64 time=3.91 ms

--- 203.0.113.10 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 1.067/2.490/3.914/1.423 ms
```
nmap -Pn -p 22,80,1194 203.0.113.10
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-15 17:46 +0000
Nmap scan report for 203.0.113.10
Host is up (0.0053s latency).

PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   filtered http
1194/tcp filtered openvpn

Nmap done: 1 IP address (1 host up) scanned in 1.82 seconds
```
ssh dmz@203.0.113.10
```text
dmz@203.0.113.10's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-44-generic x86_64)

 * Documentation:  https://docs.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of mar 15 dic 2026 17:47:10 UTC

  System load:             0.09
  Usage of /:              48.3% of 11.21GB
  Memory usage:            18%
  Swap usage:              0%
  Processes:               114
  Users logged in:         1
  IPv4 address for enp0s3: 10.0.2.15
  IPv6 address for enp0s3: fd17:625c:f037:2:a00:27ff:fea6:2d4f

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

El mantenimiento de seguridad expandido para Applications está desactivado

Se pueden aplicar 69 actualizaciones de forma inmediata.
Para ver estas actualizaciones adicionales, ejecute: apt list --upgradable

Active ESM Apps para recibir futuras actualizaciones de seguridad adicionales.
Vea https://ubuntu.com/esm o ejecute «sudo pro status»


Last login: Tue Dec 15 17:17:36 2026 from 192.168.56.1
dmz@dmz:~$
```

| Prueba | Resultado esperado | Resultado obtenido |
| :--- | :--- | :--- |
| ping | Responde correctamente (0% pérdida de paquetes) | Responde (2 packets transmitted, 2 received, 0% packet loss) |
| ssh (22) | Puerto open en nmap y permite iniciar sesión SSH | Puerto 22/tcp open en nmap y pide contraseña / conecta por SSH |
| puerto 80 | Puerto filtered (bloqueado por la política drop) | Puerto 80/tcp filtered en nmap |

## Parte B · Cortafuegos de paso

Ahora protegemos a srv-hmi: el tráfico del cliente pasa por dmz-vpn, no va dirigido a ella.

### B.1 Listado de reglas

| # | Origen | Destino | Protocolo / puerto | Acción | Motivo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | cualquiera (conexiones ya aceptadas) | cualquiera | estado established,related | accept | Que vuelvan las respuestas de conexiones ya aceptadas |
| 2 | cliente (203.0.113.50) | srv-hmi (10.0.20.20) | tcp / 8080 | accept | Permitir abrir conexiones web a srv-hmi |
| 3 | cliente (203.0.113.50) | srv-hmi (10.0.20.20) | icmp (echo-request) | accept | Permitir ping desde cliente a srv-hmi |
| Política | cualquiera (EXT / LAN) | cualquiera (LAN / EXT) | cualquiera | drop | Descartar todo el resto del tráfico de paso |

### B.2 Escribirlas

En dmz:
sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'
sudo nft add rule inet practica forward ct state established,related accept
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
sudo nft add rule inet practica forward ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
sudo nft add chain inet practica forward '{ policy drop ; }'
sudo nft -a list chain inet practica forward
```text
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 8
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
        }
}
```

En cliente:
curl -m 5 http://10.0.20.20:8080/
```text
<!DOCTYPE HTML>
<html lang="en">
<head>
<meta charset="utf-8">
<style type="text/css">
:root {
color-scheme: light dark;
}
</style>
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href=".bash_history">.bash_history</a></li>
<li><a href=".bash_logout">.bash_logout</a></li>
<li><a href=".bashrc">.bashrc</a></li>
<li><a href=".cache/">.cache/</a></li>
<li><a href=".profile">.profile</a></li>
<li><a href=".ssh/">.ssh/</a></li>
</ul>
<hr>
</body>
</html>
```
ping -c 2 10.0.20.20
```text
PING 10.0.20.20 (10.0.20.20) 56(84) bytes of data.
64 bytes from 10.0.20.20: icmp_seq=1 ttl=63 time=3.78 ms
64 bytes from 10.0.20.20: icmp_seq=2 ttl=63 time=10.8 ms

--- 10.0.20.20 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1011ms
rtt min/avg/max/mdev = 3.783/7.296/10.810/3.513 ms
```
nmap -Pn -p 22,8080 10.0.20.20
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-15 18:09 +0000
Nmap scan report for 10.0.20.20
Host is up (0.0045s latency).

PORT     STATE    SERVICE
22/tcp   filtered ssh
8080/tcp open     http-proxy

Nmap done: 1 IP address (1 host up) scanned in 1.81 seconds
```

### B.3 Qué pasa si falta la regla de estado

en hmi:
sudo tcpdump -ni any tcp port 8080
```text
tcpdump: WARNING: any: That device doesn't support promiscuous mode
(Promiscuous mode not supported on the "any" device)
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on any, link-type LINUX_SLL2 (Linux cooked v2), snapshot length 262144 bytes
```
Ahora desde dmz:
sudo nft -a list chain inet practica forward
```text
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 8
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
        }
}
```
sudo nft delete rule inet practica forward handle 8

desde cliente:
curl -m 5 http://10.0.20.20:8080/
```text
curl: (28) Connection timed out after 5002 milliseconds
```
Y en hmi:
```text
18:13:27.058400 enp0s8 In  IP 203.0.113.50.49476 > 10.0.20.20.8080: Flags [S], seq 652947062, win 64240, options [mss 1460,sackOK,TS val 2700102804 ecr 0,nop,wscale 8], length 0
18:13:27.058436 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404451036 ecr 2700102804,nop,wscale 8], length 0
18:13:28.115406 enp0s8 In  IP 203.0.113.50.49476 > 10.0.20.20.8080: Flags [S], seq 652947062, win 64240, options [mss 1460,sackOK,TS val 2700103862 ecr 0,nop,wscale 8], length 0
18:13:28.115438 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404452093 ecr 2700102804,nop,wscale 8], length 0
18:13:29.138804 enp0s8 In  IP 203.0.113.50.49476 > 10.0.20.20.8080: Flags [S], seq 652947062, win 64240, options [mss 1460,sackOK,TS val 2700104885 ecr 0,nop,wscale 8], length 0
18:13:29.138858 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404453117 ecr 2700102804,nop,wscale 8], length 0
18:13:30.163300 enp0s8 In  IP 203.0.113.50.49476 > 10.0.20.20.8080: Flags [S], seq 652947062, win 64240, options [mss 1460,sackOK,TS val 2700105909 ecr 0,nop,wscale 8], length 0
18:13:30.163339 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404454141 ecr 2700102804,nop,wscale 8], length 0
18:13:31.186513 enp0s8 In  IP 203.0.113.50.49476 > 10.0.20.20.8080: Flags [S], seq 652947062, win 64240, options [mss 1460,sackOK,TS val 2700106933 ecr 0,nop,wscale 8], length 0
18:13:31.186547 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404455164 ecr 2700102804,nop,wscale 8], length 0
18:13:32.217915 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404456196 ecr 2700102804,nop,wscale 8], length 0
18:13:34.265978 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404458244 ecr 2700102804,nop,wscale 8], length 0
18:13:38.298081 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404462276 ecr 2700102804,nop,wscale 8], length 0
18:13:46.554649 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404470532 ecr 2700102804,nop,wscale 8], length 0
18:14:02.938091 enp0s8 Out IP 10.0.20.20.8080 > 203.0.113.50.49476: Flags [S.], seq 2164859820, ack 652947063, win 65160, options [mss 1460,sackOK,TS val 3404486916 ecr 2700102804,nop,wscale 8], length 0
```
restauramos en dmz con:
sudo nft insert rule inet practica forward ct state established,related accept
sudo nft -a list chain inet practica forward

y ahora en cliete:
curl -m 5 http://10.0.20.20:8080/
```text
<!DOCTYPE HTML>
<html lang="en">
<head>
<meta charset="utf-8">
<style type="text/css">
:root {
color-scheme: light dark;
}
</style>
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href=".bash_history">.bash_history</a></li>
<li><a href=".bash_logout">.bash_logout</a></li>
<li><a href=".bashrc">.bashrc</a></li>
<li><a href=".cache/">.cache/</a></li>
<li><a href=".profile">.profile</a></li>
<li><a href=".ssh/">.ssh/</a></li>
</ul>
<hr>
</body>
</html>
```

¿Qué ve el cliente? 

Un error de tiempo de espera agotado . Desde el punto de vista del cliente el servidor simplemente no responde.

¿Qué ves en tcpdump? 

Se ven paquetes Flags  llegando desde 203.0.113.50 hacia 10.0.20.20.8080, seguidos inmediatamente de respuestas saliendo desde 10.0.20.20.8080 hacia 203.0.113.50, que se repiten varias veces sin llegar a completarse el handshake.

¿Llega el SYN a srv-hmi? 

Sí, llega sin problema porque en dmz-vpn sigue existiendo la regla que acepta el tráfico de 203.0.113.50 hacia 10.0.20.20 por el puerto 8080/tcp.

¿Qué hace srv-hmi y por qué no llega la respuesta? 

srv-hmi procesa la petición con normalidad y envía el SYN-ACK de vuelta hacia 203.0.113.50 a través de dmz-vpn. Sin embargo, al pasar por la cadena forward de dmz-vpn, ese paquete de vuelta no coincide con ninguna regla y, al haber borrado su norma, la política drop lo descarta silenciosamente.

### B.4 DROP frente a REJECT

Prueba 1
-

Desde dmz:
sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 drop

sudo nft -a list chain inet practica forward
```text
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 11
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
                ip daddr 10.0.20.20 tcp dport 22 drop # handle 12
        }
}
```

En cliente

time curl -m 5 http://10.0.20.20:22/
```text
curl: (28) Connection timed out after 5002 milliseconds

real    0m5,027s
user    0m0,015s
sys     0m0,010s
```

nmap -Pn -p 22 10.0.20.20
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-15 18:21 +0000
Nmap scan report for 10.0.20.20
Host is up.

PORT   STATE    SERVICE
22/tcp filtered ssh

Nmap done: 1 IP address (1 host up) scanned in 2.59 seconds
```
en dmz:

sudo nft delete rule inet practica forward handle 12

Prueba 2
-

Desde dmz:
sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject

sudo nft -a list chain inet practica forward
```text
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 11
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
                ip daddr 10.0.20.20 tcp dport 22 reject with icmp port-unreachable # handle 14
        }
}
```

En cliente

time curl -m 5 http://10.0.20.20:22/
```text
curl: (7) Failed to connect to 10.0.20.20 port 22 after 2 ms: Could not connect to server

real    0m0,030s
user    0m0,013s
sys     0m0,012s
```

nmap -Pn -p 22 10.0.20.20
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-15 18:25 +0000
Nmap scan report for 10.0.20.20
Host is up (0.0018s latency).

PORT   STATE  SERVICE
22/tcp closed ssh

Nmap done: 1 IP address (1 host up) scanned in 0.57 seconds
```
en dmz:

sudo nft delete rule inet practica forward handle 14

Prueba 3
-

Desde dmz:
sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject with tcp reset

sudo nft -a list chain inet practica forward
```text
table inet practica {
        chain forward { # handle 7
                type filter hook forward priority filter; policy drop;
                ct state established,related accept # handle 11
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept # handle 9
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept # handle 10
                ip daddr 10.0.20.20 tcp dport 22 reject with tcp reset # handle 15
        }
}
```

En cliente

time curl -m 5 http://10.0.20.20:22/
```text
curl: (7) Failed to connect to 10.0.20.20 port 22 after 2 ms: Could not connect to server

real    0m0,029s
user    0m0,012s
sys     0m0,012s
```

nmap -Pn -p 22 10.0.20.20
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-15 18:27 +0000
Nmap scan report for 10.0.20.20
Host is up (0.0026s latency).

PORT   STATE  SERVICE
22/tcp closed ssh

Nmap done: 1 IP address (1 host up) scanned in 0.57 seconds
```
en dmz:

sudo nft delete rule inet practica forward handle 15

| Acción | curl: ¿cuánto tarda? ¿qué error? | nmap: estado del puerto |
| :--- | :--- | :--- |
| drop | ~5 segundos (real 0m5.00x s). Error: curl: (28) Connection timed out | filtered |
| reject | Inmediato (real 0m0.01x s). Error: curl: (7) Failed to connect ... No route to host (ICMP port unreachable) | filtered |
| reject with tcp reset | Inmediato (real 0m0.01x s). Error: curl: (7) Failed to connect ... Connection refused | closed |

¿Cuál elegirías hacia Internet? 

El drop al descartar en silencio sin devolver ningún paquete de respuesta, no confirmas al atacante que existe un cortafuegos o un equipo activo detrás, y además ralentizas sus escaneos de puertos al obligarle a esperar timeouts en cada intento.

¿Y hacia los usuarios de la LAN? 

El reject porque en  la red interna interesa que las aplicaciones y usuarios fallen al instante con un error claro en lugar de quedarse bloqueados esperando timeouts largos, lo que además facilita el diagnóstico de problemas de red.

### B.5 Contadores y registro

En dmz:
sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter
sudo nft list chain inet practica forward
```text
table inet practica {
        chain forward {
                type filter hook forward priority filter; policy drop;
                ct state established,related accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
                limit rate 5/minute burst 5 packets log prefix "FW-DROP-FWD: " counter packets 0 bytes 0
        }
}
```
desde cliente:

nmap -Pn -p 20-30 10.0.20.20
```text
Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-15 18:32 +0000
Nmap scan report for 10.0.20.20
Host is up.

PORT   STATE    SERVICE
20/tcp filtered ftp-data
21/tcp filtered ftp
22/tcp filtered ssh
23/tcp filtered telnet
24/tcp filtered priv-mail
25/tcp filtered smtp
26/tcp filtered rsftp
27/tcp filtered nsw-fe
28/tcp filtered unknown
29/tcp filtered msg-icp
30/tcp filtered unknown

Nmap done: 1 IP address (1 host up) scanned in 5.68 seconds
```

en dmz:

sudo journalctl -k | grep FW-DROP
```text
dic 15 18:33:00 dmz kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=08:00:27:f0:30:61:08:00:27:be:fa:13:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=8215 DF PROTO=TCP SPT=49530 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
dic 15 18:33:00 dmz kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=08:00:27:f0:30:61:08:00:27:be:fa:13:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=17776 DF PROTO=TCP SPT=42544 DPT=23 WINDOW=64240 RES=0x00 SYN URGP=0
dic 15 18:33:00 dmz kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=08:00:27:f0:30:61:08:00:27:be:fa:13:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=40789 DF PROTO=TCP SPT=49030 DPT=25 WINDOW=64240 RES=0x00 SYN URGP=0
dic 15 18:33:00 dmz kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=08:00:27:f0:30:61:08:00:27:be:fa:13:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=24654 DF PROTO=TCP SPT=39004 DPT=21 WINDOW=64240 RES=0x00 SYN URGP=0
dic 15 18:33:00 dmz kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=08:00:27:f0:30:61:08:00:27:be:fa:13:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=37809 DF PROTO=TCP SPT=53488 DPT=28 WINDOW=64240 RES=0x00 SYN URGP=0
```

sudo nft list chain inet practica forward
```text
table inet practica {
        chain forward {
                type filter hook forward priority filter; policy drop;
                ct state established,related accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
                ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
                limit rate 5/minute burst 5 packets log prefix "FW-DROP-FWD: " counter packets 5 bytes 300
        }
}
```

IN=: Interfaz de red por la que entra el paquete en dmz-vpn (en tu caso enp0s8, la interfaz EXT).

OUT=: Interfaz de red por la que saldría el paquete tras enrutarse (en tu caso enp0s9, la interfaz LAN hacia srv-hmi).

SRC=: Dirección IP de origen del paquete (203.0.113.50, cliente).

DST=: Dirección IP de destino del paquete (10.0.20.20, srv-hmi).

PROTO=: Protocolo de la capa de transporte (TCP).

DPT=: Puerto de destino (Destination Port) al que intenta conectarse el paquete 

Counter: Cuenta el número total de paquetes (packets) y bytes (bytes) que han coincidido con esa regla

## Parte C · Fichero y persistencia

en DMZ: nano ~/practica4.nft
```text
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname "enp0s10" accept
    ip saddr 203.0.113.50 tcp dport 22 accept
    icmp type echo-request accept
    udp dport 1194 accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip saddr 203.0.113.50 ip daddr 10.0.20.20 tcp dport 8080 accept
    ip saddr 203.0.113.50 ip daddr 10.0.20.20 icmp type echo-request accept
    limit rate 5/minute log prefix "FW-DROP-FWD: " counter
  }
}
```

Guarda con Ctrl+O y sal con Ctrl+X.

sudo nft -c -f ~/practica4.nft

¿Qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?

Carga atómica: nftables aplica flush ruleset y todas las reglas en una sola operación transaccional; no existen momentos intermedios sin protección ni riesgo de bloquearte el acceso SSH mientras escribes reglas.

Validación previa: Permite comprobar la sintaxis con nft -c -f antes de tocar el cortafuegos en producción.

Persistencia y mantenibilidad: El fichero queda documentado, es reproducible tras un reinicio y es mucho más fácil de revisar o versionar que comandos sueltos en terminal.

## Preguntas de reflexión

1. ¿Por qué las reglas que protegen a srv-hmi van en forward y no en input?

La cadena input solo filtra el tráfico cuyo destino final es la propia máquina que hace de cortafuegos (dmz-vpn). Como el tráfico del cliente hacia srv-hmi (10.0.20.20) no va dirigido a dmz-vpn, sino que solo la atraviesa en ruta hacia la LAN, el kernel lo procesa en la cadena forward.

2. ¿Qué significa que "el primer veredicto gana"? Pon un ejemplo de tu práctica.

Significa que nftables evalúa las reglas de una cadena secuencialmente de arriba abajo y, en cuanto un paquete coincide con una regla que tiene un veredicto terminal (accept, drop o reject), aplica esa acción inmediatamente y deja de evaluar el resto de reglas.

En ~/roto.nft, la regla ip saddr 203.0.113.0/24 counter drop está colocada encima de la regla que permite el puerto 8080. Al llegar el tráfico de cliente (203.0.113.50), coincide primero con el drop y se descarta antes de llegar siquiera a evaluarse la regla accept del 8080.

3. En B.3 el fallo se ve en el servidor y no en el cliente. ¿Qué herramienta usaste para verlo y por qué es importante saber dónde mirar?

Se usó tcpdump en srv-hmi (sudo tcpdump -ni any tcp port 8080). Es fundamental saber dónde mirar porque en cliente solo se observa un timeout genérico que podría deberse a muchas causas (servicio caído, ruta mal configurada, regla de ida bloqueada, etc.). Al capturar tráfico en srv-hmi y ver llegar los paquetes SYN y salir los SYN-ACK, se confirma de inmediato que la ida funciona y que el problema está en el tráfico de vuelta bloqueado por el cortafuegos.

4. ¿Qué diferencia hay entre nmap mostrando filtered y closed? ¿Qué información le das a un atacante en cada caso?

filtered: nmap no recibe confirmación de si el puerto está abierto o cerrado porque un cortafuegos está descartando los paquetes. Al atacante no le confirmas si hay un servicio detrás ni si el equipo está respondiendo, y además ralentizas su escaneo con timeouts.

closed: el destino devuelve un paquete TCP RST. Al atacante le confirmas que la máquina está viva, accesible y que el tráfico llega hasta ese puerto, solo que no hay ningún servicio escuchando en él.

5. Si mañana añades un servicio nuevo en srv-hmi, ¿qué tendrías que tocar en el cortafuegos? ¿Y si lo olvidas?

Habría que añadir una nueva regla accept en la cadena forward de dmz-vpn (y en el fichero persistente ~/practica4.nft o /etc/nftables.conf) permitiendo explícitamente el protocolo y puerto de destino del nuevo servicio hacia 10.0.20.20 desde los orígenes autorizados. Si lo olvidas, el servicio funcionará localmente en srv-hmi, pero nadie desde fuera podrá acceder a él porque la política por defecto (policy drop) descartará todas las conexiones entrantes.

6. ¿Por qué se comprueba un fichero con nft -c antes de cargarlo?

Porque la opción -c (check) valida la sintaxis completa del fichero sin modificar las reglas activas en memoria. Así se detectan errores tipográficos o de estructura antes de aplicar un flush ruleset que, si fallara a mitad de carga, podría dejar el servidor desprotegido o cortar el acceso remoto por SSH.




# Práctica 4 · Cortafuegos con nftables, a mano

## Antes de empezar

1. Haz un snapshot de dmz-vpn, srv-hmi y cliente.

2. En dmz-vpn, guarda lo que hay ahora:

sudo cp /etc/nftables.conf ~/nftables.conf.p2
```text
```

sudo nft list ruleset > ~/ruleset-p2.nft
```text
```

3. En dmz-vpn comprueba que reenvía tráfico:

sysctl net.ipv4.ip_forward debe dar 1.
```text
```

4. En srv-hmi comprueba qué escucha:
ss -tlnp
```text
```

Si no hay nada en el puerto 8080, levanta un servicio de prueba:

python3 -m http.server 8080 --bind 10.0.20.20
```text
```

(déjalo en una terminal aparte).

5. En cliente, añade la ruta hacia la LAN a través de dmz-vpn (no es permanente):

sudo ip route add 10.0.20.0/24 via 203.0.113.10
```text
```

6. Prueba que, sin cortafuegos propio, el cliente llega:

curl -m 5 http://10.0.20.20:8080/ 
```text
```

debe responder. Si no responde, resuélvelo antes de seguir.

## Parte A · Cortafuegos del propio equipo (cadena input)

Protegemos a dmz-vpn: ¿quién puede hablar con ella?

### A.1 Tabla de reglas (antes de escribir comandos)

| # |	Origen	| Protocolo / puerto	| Acción	| Motivo |
| --- | --- | --- | --- | --- |
| 1 | cualquiera ya aceptadas | estado established,related | accept | Que vuelvan las respuestas |
| 2 | interfaz de gestión enp0s3 | cualquiera | accept | Para no quedarnos sin acceso |
| 3 | --- | --- | --- | --- |
| 4 | --- | --- | --- | --- |
| 5 | --- | --- | --- | --- |

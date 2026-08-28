# Plan de direccionamiento

## Redes LAN

| Dispositivo | LAN | Interfaz LAN | Dirección entre sedes |
|---|---|---|---|
| R-CENTRAL | `192.168.0.0/24` | `192.168.0.254` | `172.16.0.1/16` |
| R-SUCURSAL-1 | `192.168.1.0/24` | `192.168.1.254` | `172.16.1.1/16` |
| R-SUCURSAL-2 | `192.168.2.0/24` | `192.168.2.254` | `172.16.2.1/16` |
| R-SUCURSAL-3 | `192.168.3.0/24` | `192.168.3.254` | `172.16.3.1/16` |
| R-SOPORTE-IT | `10.0.0.0/8` | `10.0.0.254` | `172.16.0.4/16` |

Todas las direcciones `172.16.x.x` pertenecen a la red compartida `172.16.0.0/16` y se comunican mediante `SW-INTERSEDES`.

## Servidores DHCP

| Servidor | Dirección fija | Gateway | Pool DHCP |
|---|---|---|---|
| DHCP-CENTRAL | `192.168.0.1/24` | `192.168.0.254` | `192.168.0.100–109` |
| DHCP-SUC1 | `192.168.1.1/24` | `192.168.1.254` | `192.168.1.100–109` |
| DHCP-SUC2 | `192.168.2.1/24` | `192.168.2.254` | `192.168.2.100–109` |
| DHCP-SUC3 | `192.168.3.1/24` | `192.168.3.254` | `192.168.3.100–109` |

Cada pool admite un máximo de diez usuarios.

## Soporte IT

| Equipo | Dirección | Máscara | Gateway |
|---|---|---|---|
| PC-IT-1 | `10.0.0.100` | `255.0.0.0` | `10.0.0.254` |
| PC-IT-2 | `10.0.0.101` | `255.0.0.0` | `10.0.0.254` |

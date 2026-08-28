# Pruebas de conectividad

## DHCP en Sucursal 1

```text
IPv4 Address:    192.168.1.100
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.254
DHCP Server:     192.168.1.1
```

También se verificaron asignaciones correctas en Casa Central (`192.168.0.101`), Sucursal 2 (`192.168.2.100`) y Sucursal 3 (`192.168.3.100`).

## Política desde Sucursal 1

| Destino | Resultado |
|---|---|
| Gateway local `192.168.1.254` | 4/4 respuestas |
| Servidor Central `192.168.0.1` | Comunicación correcta |
| Gateway Soporte IT `10.0.0.254` | 4/4 respuestas |
| Servidor Sucursal 2 `192.168.2.1` | 0/4, destino inalcanzable |

El intento hacia Sucursal 2 devolvió:

```text
Reply from 192.168.1.254: Destination host unreachable.
```

Esto demuestra que R-SUCURSAL-1 no posee una ruta hacia `192.168.2.0/24`.

## Acceso desde Soporte IT

Desde `10.0.0.100` se obtuvieron cuatro respuestas de cada servidor:

```text
192.168.0.1
192.168.1.1
192.168.2.1
192.168.3.1
```

Las respuestas de hosts remotos presentaron `TTL=126`, coherente con un recorrido a través de dos routers.

## Acceso desde Casa Central

Desde una PC de Casa Central se verificó 0 % de pérdida hacia:

```text
192.168.1.1
192.168.2.1
192.168.3.1
10.0.0.100
```

Las pruebas confirman el cumplimiento de las tres políticas de comunicación definidas para el laboratorio.

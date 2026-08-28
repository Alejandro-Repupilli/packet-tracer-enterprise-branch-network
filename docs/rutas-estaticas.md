# Rutas estáticas

## R-CENTRAL

```text
ip route 192.168.1.0 255.255.255.0 172.16.1.1
ip route 192.168.2.0 255.255.255.0 172.16.2.1
ip route 192.168.3.0 255.255.255.0 172.16.3.1
ip route 10.0.0.0 255.0.0.0 172.16.0.4
```

## R-SUCURSAL-1

```text
ip route 192.168.0.0 255.255.255.0 172.16.0.1
ip route 10.0.0.0 255.0.0.0 172.16.0.4
```

## R-SUCURSAL-2

```text
ip route 192.168.0.0 255.255.255.0 172.16.0.1
ip route 10.0.0.0 255.0.0.0 172.16.0.4
```

## R-SUCURSAL-3

```text
ip route 192.168.0.0 255.255.255.0 172.16.0.1
ip route 10.0.0.0 255.0.0.0 172.16.0.4
```

## R-SOPORTE-IT

```text
ip route 192.168.0.0 255.255.255.0 172.16.0.1
ip route 192.168.1.0 255.255.255.0 172.16.1.1
ip route 192.168.2.0 255.255.255.0 172.16.2.1
ip route 192.168.3.0 255.255.255.0 172.16.3.1
```

Las sucursales no incluyen rutas hacia las LAN de las otras sucursales. Por esa razón, un intento de comunicación devuelve `Destination host unreachable` desde el gateway local.

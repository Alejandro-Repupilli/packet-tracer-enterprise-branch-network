# Red empresarial multisede con rutas estáticas y DHCP

Laboratorio educativo desarrollado en Cisco Packet Tracer que representa una organización con casa central, tres sucursales y un área de Soporte IT.

El proyecto combina direccionamiento IPv4, DHCP local, rutas estáticas selectivas y pruebas de conectividad para aplicar diferentes políticas de comunicación entre las sedes.

![Topología de la red empresarial](docs/topologia.png)

## Objetivos

- Diseñar una red empresarial compuesta por cinco sectores.
- Utilizar una red compartida para interconectar los routers de las sedes.
- Configurar servidores DHCP con un rango de diez direcciones por LAN.
- Implementar rutas estáticas de acuerdo con políticas de acceso específicas.
- Verificar conectividad y aislamiento mediante `ping`.
- Interpretar tablas de enrutamiento y valores TTL.

## Políticas de comunicación

| Origen | Destinos permitidos | Destinos no configurados |
|---|---|---|
| Casa Central | Todas las sucursales y Soporte IT | Ninguno |
| Sucursal 1 | Casa Central y Soporte IT | Sucursales 2 y 3 |
| Sucursal 2 | Casa Central y Soporte IT | Sucursales 1 y 3 |
| Sucursal 3 | Casa Central y Soporte IT | Sucursales 1 y 2 |
| Soporte IT | Toda la red | Ninguno |

Las restricciones entre sucursales se implementan mediante **enrutamiento estático selectivo**: cada router de sucursal contiene únicamente las rutas hacia Casa Central y Soporte IT.

## Direccionamiento

| Sector | LAN | Gateway | Servidor DHCP | Rango de clientes |
|---|---|---|---|---|
| Casa Central | `192.168.0.0/24` | `192.168.0.254` | `192.168.0.1` | `192.168.0.100–109` |
| Sucursal 1 | `192.168.1.0/24` | `192.168.1.254` | `192.168.1.1` | `192.168.1.100–109` |
| Sucursal 2 | `192.168.2.0/24` | `192.168.2.254` | `192.168.2.1` | `192.168.2.100–109` |
| Sucursal 3 | `192.168.3.0/24` | `192.168.3.254` | `192.168.3.1` | `192.168.3.100–109` |
| Soporte IT | `10.0.0.0/8` | `10.0.0.254` | Configuración estática | `10.0.0.100–101` |

Los routers se interconectan mediante la red compartida `172.16.0.0/16`.

La tabla completa se encuentra en [Direccionamiento](docs/direccionamiento.md).

## Componentes

- 5 routers.
- 6 switches: uno por sector y uno para la interconexión entre sedes.
- 4 servidores DHCP.
- 11 computadoras cliente.
- Enlaces Gigabit Ethernet.

## Pruebas destacadas

Desde una PC de Sucursal 1 se comprobó:

- Acceso al gateway local.
- Acceso al servidor de Casa Central.
- Acceso a Soporte IT.
- Ausencia de ruta hacia Sucursal 2.

Desde Soporte IT y Casa Central se confirmó acceso a las cuatro LAN remotas. Los resultados se documentan en [Pruebas de conectividad](docs/pruebas-conectividad.md).

## Cómo utilizar el laboratorio

1. Descargar o clonar el repositorio.
2. Abrir [`lab/red-empresarial-rutas-estaticas-dhcp.pkt`](lab/red-empresarial-rutas-estaticas-dhcp.pkt) con Cisco Packet Tracer.
3. Esperar a que los enlaces se encuentren activos.
4. Abrir una PC y acceder a **Desktop → Command Prompt**.
5. Ejecutar `ipconfig /all` para comprobar DHCP o direccionamiento estático.
6. Utilizar `ping` para validar destinos permitidos y aislados.
7. En cada router, ejecutar `show ip route` para analizar sus rutas.

## Decisiones del diseño

- Los servidores utilizan la primera dirección utilizable de cada LAN.
- Los routers utilizan la dirección `.254` como gateway.
- Los clientes DHCP reciben diez direcciones, desde `.100` hasta `.109`.
- Soporte IT utiliza direcciones estáticas debido a que su LAN no posee servidor DHCP.
- La ausencia de rutas entre sucursales implementa el aislamiento funcional solicitado.

## Mejoras futuras

- Incorporar ACL extendidas para reforzar las políticas de seguridad.
- Implementar un servidor DNS interno.
- Separar la interconexión entre sedes mediante enlaces punto a punto.
- Comparar el diseño estático con OSPF.
- Agregar redundancia de routers y enlaces.
- Configurar servicios HTTP o DNS en los servidores para ampliar las pruebas.

## Autor

**Alejandro Repupilli**  
Estudiante de Redes Informáticas y Telecomunicaciones.

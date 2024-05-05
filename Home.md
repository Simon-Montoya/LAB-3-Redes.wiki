## Introducción



El proyecto tiene como objetivo principal consolidar los conocimientos relacionados con redes LAN, WLAN, VLAN, IPv4 y subneteo, a través de la construcción y configuración de redes de área Campus en la plataforma de simulación Packet Tracer. Se implementarán servicios esenciales como DHCP y DNS, y se realizará un análisis detallado del flujo de datos en la red.

## Configuración de la Red

Para comenzar, se empleó el cableado estructurado previamente establecido en la Sala de Redes. La topología de red requerida se configuró según las especificaciones proporcionadas, con especial atención a los requisitos mínimos:

1. Comunicación entre los usuarios de la misma VLAN en la red “Campus”.
2. Comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus”.
3. Soporte para el protocolo PVRST y 802.1Q trunking en las LANs.
4. Soporte para el enrutamiento RIPv2 en las interfaces de los routers requeridos.

## Subneteo

Aunque se habían realizado las conexiones correctamente, no se tenían las direcciones lógicas necesarias para que la red funcionara. Por lo cual es siguiente paso fue hacer el Subneteo de las 3 redes necesarias para la simulación, 

## Configuración de Nodos Intermedios

Ya después de haber hecho el Subneteo y haber obtenido las subredes para las VLANs al igual que los default Gateway y sus mascaras de subred se crearon, las VLANs en cada switch y el router de la red “Campus”




## Asignación de Direcciones IP

Se realizó un esquema de direccionamiento IPv4 tomando en cuenta los espacios de direccionamiento proporcionados en los requisitos del proyecto. Las direcciones IP de las interfaces de red de los nodos terminales se configuraron dinámicamente utilizando el protocolo DHCP, mientras que las interfaces de los routers y servidores se asignaron manualmente. Se construyó una tabla de direccionamiento que detalla esta asignación para toda la topología de red.

## Configuración de Servicios

Se configuraron los servicios esenciales DHCP y DNS en servidores designados. El servidor DHCP se encargó de asignar direcciones IP dinámicas a los nodos terminales, mientras que el servidor DNS facilitó la resolución de nombres de dominio para acceder a la página web alojada en el servidor web.

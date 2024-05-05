
# LAB #3 Simon Montoya, Juan felipe Gomez , Maria Alejandra Cabrera


## Introducción



El proyecto tiene como objetivo principal consolidar los conocimientos relacionados con redes LAN, WLAN, VLAN, IPv4 y subneteo, a través de la construcción y configuración de redes de área Campus en la plataforma de simulación Packet Tracer. Se implementarán servicios esenciales como DHCP y DNS, y se realizará un análisis detallado del flujo de datos en la red.

## Configuración de la Red

Para comenzar, se empleó el cableado estructurado previamente establecido en la Sala de Redes. La topología de red requerida se configuró según las especificaciones proporcionadas, con especial atención a los requisitos mínimos:

1. Comunicación entre los usuarios de la misma VLAN en la red “Campus”.
2. Comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus”.
3. Soporte para el protocolo PVRST y 802.1Q trunking en las LANs.
4. Soporte para el enrutamiento RIPv2 en las interfaces de los routers requeridos.

![Captura de pantalla 2024-05-05 145850](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/3903c7a8-fbbe-419c-b5cb-f5306ca62c63)

![Captura de pantalla 2024-05-05 145833](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/413cb8e9-f77d-417c-abc4-168154960e36)

![Captura de pantalla 2024-05-05 145806](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/b46db44d-1b35-45e7-bdd6-70fe0b04e772)



## Subneteo

Aunque se habían realizado las conexiones correctamente, no se tenían las direcciones lógicas necesarias para que la red funcionara. Por lo cual es siguiente paso fue hacer el Subneteo de las 3 redes necesarias para la simulación, 

![Captura de pantalla 2024-05-05 152007](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/94f0da4b-7ae2-4fd6-ae59-c0d2fb566e49)


## Configuración de Nodos Intermedios

Ya después de haber hecho el Subneteo y haber obtenido las subredes para las VLANs al igual que los default Gateway y sus mascaras de subred se crearon, las VLANs en cada switch y el router de la red “Campus”


![Captura de pantalla 2024-05-05 145959](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/d5062b5d-60a7-48f1-aa4e-64ea1a8a107e)



## Asignación de Direcciones IP

Se realizó un esquema de direccionamiento IPv4 tomando en cuenta los espacios de direccionamiento proporcionados en los requisitos del proyecto. Las direcciones IP de las interfaces de red de los nodos terminales se configuraron dinámicamente utilizando el protocolo DHCP, mientras que las interfaces de los routers y servidores se asignaron manualmente. Se construyó una tabla de direccionamiento que detalla esta asignación para toda la topología de red.

## Configuración de Servicios

Se configuraron los servicios esenciales DHCP y DNS en servidores designados. El servidor DHCP se encargó de asignar direcciones IP dinámicas a los nodos terminales, mientras que el servidor DNS facilitó la resolución de nombres de dominio para acceder a la página web alojada en el servidor web.

![Captura de pantalla 2024-05-05 145932](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/715a6e72-b86f-4026-8419-035c2be01bcd)

![Captura de pantalla 2024-05-05 145911](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/bb13c16a-5f7d-4808-b2fd-db0f6a56dbf8)


![Captura de pantalla 2024-05-05 150032](https://github.com/Simon-Montoya/LAB-3-Redes/assets/159563090/33ba3fae-cc35-4fb9-b659-aaf6f28e19ff)




## Referencias

[1] JareFilms. (2014, Noviembre 25). Tutorial Packet Tracer Configurar DHCP, Rip y Servidor de Email. [Video]. Disponible en: https://www.youtube.com/watch?v=xz6DFFsEkbs&t=761s. [Accedido: Mayo 5, 2024].


[2] EL Profe Garcia. (2013, Enero 30). WEB & DNS Servidor con Cisco- Packet Tracer. [Video]. Disponible en: https://www.youtube.com/watch?v=JTAvQQ5PPmk. [Accedido: Mayo 5, 2024].


[3] InicioNG. (2022, Mayo 20). Cisco Packet Tracer – video 3: Enrutamiento Dinámico RIPv2, creación y configuración de una red. [Video]. Disponible en:
https://www.youtube.com/watch?v=tzqrFPQ8JpY&t=1446s . [Accedido: Mayo 5, 2024].





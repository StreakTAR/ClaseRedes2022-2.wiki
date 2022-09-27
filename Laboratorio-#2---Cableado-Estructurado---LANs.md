Para el desarrollo de esta práctica emplee el cableado estructurado de la Sala de Redes (workshop#4). Construya una LAN en la sala de redes emulado en Cisco Packet Tracer, al igual simule y analice el trafico generado dentro de la LAN al diagnosticar la conectividad entre PC's y estos con su puerta de enlace (Gateway).

# Objetivos.
1. Recordar los conceptos relacionados con redes de área local (LAN).
2. Construir una LAN en la sala de redes emulado en CISCO Packet Tracer.
3. Realizar tareas de configuración básica de dispositivos de red switch LAN y router CISCO.
4. Configurar VLAN y el protocolo Spanning Tree (STP, 802.1D) en switches CISCO.
5. Simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway).
6. Sustentar los resultados obtenidos en la práctica por medio de un video.
# Procedimiento, Resultado y Análisis.
## Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811.

# Materiales

● 1 PC.

● Cableado estructurado Sala de redes

● Cisco Packet Tracer.


# Paso 1
Se basa en la documentación del laboratorio en donde el pc1 tiene una ip 10.x.30.7 donde la x se reemplaza con el numero de grupo (6) por lo que queda 10.9.30.7 con una subnet mask 255.255.255.0 y el default gateway resultaria 10.9.30.1.
Esta configuración se realizó con el fin de tener un funcionamiento óptimo del router y del switch.

# Paso 2
Hacer la configuración de la ip y la subnet mask de cada pc reemplazando la x por el 6.

# Paso 3
Verificar de que se hicieron las vlan y que un envío de paquete de datos no pase a un pc que no pertenece a su vlan.
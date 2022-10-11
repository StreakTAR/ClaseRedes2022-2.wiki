# Objetivos
- Afianzar los conceptos relacionados con redes LAN, VLAN, IPv4 y Subneteo.
- Plantear una propuesta de solución para la división de redes por medio del protocolo IP versión 4 y Subneteo.
- Construir una LAN en la sala de redes emulado en CISCO Packet Tracer.
- Realizar tareas de configuración básica de dispositivos de red switch LAN y router CISCO.
- Configurar VLAN y el protocolo Spanning Tree (STP, 802.1D) en switches CISCO.
- Simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway).
- Sustentar los resultados obtenidos en la práctica por medio de un video.
- Presentar un informe de laboratorio en Bitbucket.

Para el desarrollo de esta práctica emplee el cableado estructurado de la Sala de Redes (workshop#4) y realice las siguientes tareas para la topología lógica de red de la Figura 1:
<img width="688" alt="Captura de Pantalla 2022-10-11 a la(s) 10 53 54 a m" src="https://user-images.githubusercontent.com/98617073/195140548-33676040-0a5f-41c3-b4a2-94b1c412e5ab.png">

# 1. Montaje en Cisco.
Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811.

##
##

# 2. División de redes para 254 clientes.
El administrador de red dispone el espacio de direcciones IP 190.30+9.0.0/16 . El administrador le pide a Ud. y a su equipo plantear una propuesta de división de redes para las subredes presentadas en la topología de red (Figura 1), teniendo en cuenta la información de red de la Tabla 1 y que cada VLAN requiere 254 clientes

##
##

# 3. Tabla de la topología.
Una vez planteada la división en subredes, construya la tabla de direccionamiento de toda la topología de red, teniendo en cuenta la siguiente estructura:   
<img width="575" alt="Captura de Pantalla 2022-10-11 a la(s) 11 07 08 a m" src="https://user-images.githubusercontent.com/98617073/195143514-51ecfdef-17e6-40ed-8aa4-6cd2bb37e9b7.png">

##
##

# 4. Configuración Switches y Routers.
Realice la configuración básica de los switches y router CISCO de acuerdo con el procedimiento o lista de pasos propuestos en las lecturas recomendadas. Asigne manualmente a cada una de las interfaces de red las direcciones IP de acuerdo a la tabla de direccionamiento construida en el paso anterior.

##
##

# 5. Verificar Asignaciones de IP.
Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

##
##

# 6. Crear y configurar VLANs.
Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 1.

##
##

#7.
# Inicio.
Este proyecto final busca que nosotros como estudiantes pongamos en práctica todos los conceptos adquiridos durante la asignatura y fortalezcamos las habilidades de resolución de problemas e investigación, configuración e implementación de redes y tecnologías LAN e interconexión utilizando la sala de redes emulada en Cisco Packet Tracer.

# Metodología

Para este proyecto se implemento la topología que se nos fue asignada en la guía.
![PROF-I1.png](https://i.postimg.cc/8cC4FPnM/PROF-I1.png)
Los equipos que fueron requeridos para el montaje de está topología fueron los siguientes:
* Equipos de IoT
* Router 2811
* Cloud PT
* Switches 2960
* Server
* HomeGateway
* Cable Modem
* PC
* Laptop
* SmartPhone






##
##




# 1. Comunicacion entre usuarios (misma VLAN).
Comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus”.

![image](https://user-images.githubusercontent.com/98617073/199006342-f283a6ac-4fb6-4390-a500-c33fe49f5ce1.png)

# 2. Comunicacion entre usuarios (distinta VLAN).
Comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus”.
![WhatsApp Image 2022-10-31 at 8 01 14 AM](https://user-images.githubusercontent.com/98617073/199023679-4e9362e3-aea9-4fb2-8446-7d95e01407d2.jpeg)
![WhatsApp Image 2022-10-31 at 8 01 51 AM](https://user-images.githubusercontent.com/98617073/199023705-a09223ff-7e13-425b-a206-18dd7b8e15ac.jpeg)
![WhatsApp Image 2022-10-31 at 8 01 52 AM](https://user-images.githubusercontent.com/98617073/199023735-b82e5678-de78-4bbf-a607-84ccf2ef6224.jpeg)

# 3. Soportar el protocolo PVRST.
Soportar el protocolo PVRST (Per VLAN Rapid Spanning Tree) y 802.1Q trunking en las LANs.
![PROF-I2.png](https://i.postimg.cc/Wbsd3WJR/PROF-I2.png)]

Con este protocolo se confirma que, con este protocolo se deshabilito las rutas laterales, para encontrar la mejor ruta que según el protocolo es la ruta central.

Router 1

![WhatsApp Image 2022-10-31 at 8 51 03 AM](https://user-images.githubusercontent.com/98617073/199024422-5e5de123-6297-4b58-ab06-f6c10477e33a.jpeg)

Router 0

![WhatsApp Image 2022-10-31 at 8 51 04 AM](https://user-images.githubusercontent.com/98617073/199024456-39dc33d6-4d10-4baf-a3cd-e69530b2f272.jpeg)

Router 2

![WhatsApp Image 2022-10-31 at 8 51 04 AM (1)](https://user-images.githubusercontent.com/98617073/199024483-5a075414-4756-4309-9111-6e81b2d5f0a8.jpeg)



# 4. Enrutamiento RIPv2 en routers.
Soportar el enrutamiento RIPv2 en las interfaces de routers requeridos.

![image](https://user-images.githubusercontent.com/98617073/199004006-307378d0-f2c2-495c-8ee2-14f34a393467.png)
Lo que prosigue es escribir la dirección de Fast Ethernet, después de donde dice Network, teniendo en cuenta que las conecciónes sean routers o switches.

# 5. Configurar las direcciones IP.
Para todos los pc's se utilizó el protocolo DHCP, en el servidor que tenemos designado en la parte superior, en este cada computador pertenece a una vlan especifica, con estos protocolos implementados para conexión DHCP se le otorgará a cada Pc.

## A. Campus.
Red “Campus”: 191.50+X.0.0/16. Considere la información de red de la Tabla 1 y que cada VLAN requiere 254 clientes.
![image](https://user-images.githubusercontent.com/98617073/197635524-85fe4159-0440-454f-8cfd-1f3294c55f76.png)


![image](https://user-images.githubusercontent.com/98617073/199006176-41979b5a-9eb7-4c72-ae49-5319fd6ebd14.png)



## B. WAN.
WAN (enlace seriales y Cloud): 12.130.2+X.0/24.

## C. LAN de servidores.
LAN de servidores: 209.175.100+X.0/24. Considere que la LAN requiere 30 clientes.

![WhatsApp Image 2022-10-31 at 8 56 08 AM](https://user-images.githubusercontent.com/98617073/199025257-5d71c87c-63e2-4b82-b405-59620483e285.jpeg)
![WhatsApp Image 2022-10-31 at 8 56 08 AM (1)](https://user-images.githubusercontent.com/98617073/199025282-e38624c9-598f-44d8-bff3-1f5089cad123.jpeg)
![WhatsApp Image 2022-10-31 at 8 56 09 AM](https://user-images.githubusercontent.com/98617073/199025301-d5892ee5-3603-4caf-8486-fc974fd4965d.jpeg)
![WhatsApp Image 2022-10-31 at 8 56 09 AM (1)](https://user-images.githubusercontent.com/98617073/199025325-f465063c-ce9d-4311-a558-a11c9f3e3375.jpeg)
![WhatsApp Image 2022-10-31 at 8 56 09 AM (2)](https://user-images.githubusercontent.com/98617073/199025346-34eca3ab-3b7b-44d3-8053-f0133e165323.jpeg)
![WhatsApp Image 2022-10-31 at 8 56 10 AM](https://user-images.githubusercontent.com/98617073/199025373-5c62977a-d790-4c4d-b991-b856b34ba07f.jpeg)
![WhatsApp Image 2022-10-31 at 8 56 10 AM (1)](https://user-images.githubusercontent.com/98617073/199025386-43c7e70f-1df5-497d-9f0c-77e08308a3b6.jpeg)




# 6. Para la LAN Mi casa “Inteligente”.
Para la LAN Mi casa “Inteligente”, considere la información de red de la Tabla 2 (no realizar Subneteo). Para las VLANs en la WLAN “Oficinas” considere los espacios de direcciones VLAN 5: 192.168.5+X.0/24 y VLAN 200: 192.168.200+X.0/24. Adicionalmente, tenga en cuenta la información de red de la Tabla 3 (no realizar Subneteo).
![image](https://user-images.githubusercontent.com/98617073/197635981-655335ec-adf5-481c-96fe-deb396ceb0a1.png)

![WhatsApp Image 2022-10-31 at 9 07 52 AM](https://user-images.githubusercontent.com/98617073/199028225-49051270-f01e-43a5-9dcc-47a07b919a6b.jpeg)
![WhatsApp Image 2022-10-31 at 9 07 52 AM (1)](https://user-images.githubusercontent.com/98617073/199028281-331e04f9-e0df-4868-be78-9707dc9a7fb7.jpeg)



# 7. Acceso a la página web personalizada.
Todos los usuarios, de todas las redes (i.e., “Campus”, Mi casa “inteligente”, “Oficinas”), deben tener acceso a la página web personalizada alojada en el Servidor Web. Las conexiones HTTP se deben realizar desde el puerto 80 y el nombre de dominio será gestionado por el servidor DNS. Este nombre debe tener el siguiente formato: Iniciales_nombres_estudiantes.net (e.g., jmalk.net).

![WhatsApp Image 2022-10-31 at 9 41 06 AM](https://user-images.githubusercontent.com/98617073/199035138-5a6a3825-0031-4fa0-a214-905ee39651eb.jpeg)


# 8. Acceso a interfaz de internet de las cosas.
Los nodos terminales, tipo smartphone y Laptop, deben tener también acceso a la interfaz gráfica de gestión de los dispositivos de Internet de las Cosas que se incluyen en “Mi Casa “Inteligente”.

![WhatsApp Image 2022-10-31 at 9 42 24 AM](https://user-images.githubusercontent.com/98617073/199035400-6f67a139-6c0d-4483-98fc-d4ec715fef39.jpeg)


# 9. Script basado en socket TCP.
Los PCs de la red “Campus” deben correr un script cliente basado en socket TCP y conectarse con el servidor socket-TCP corriendo en el Servidor Web. El script lo puede desarrollar en el lenguaje de programación de su preferencia y disponible en Cisco Packet Tracer (Hint. Pestaña “Programming”).

![WhatsApp Image 2022-10-31 at 9 47 18 AM](https://user-images.githubusercontent.com/98617073/199036630-bb7aa3d4-59cc-46b4-9011-c24240622341.jpeg)
![WhatsApp Image 2022-10-31 at 9 47 45 AM](https://user-images.githubusercontent.com/98617073/199036716-6521b583-59fb-4a00-bc7a-85d3327e7f84.jpeg)


# 10. Documentación de dispositivos.
Documentar las configuraciones de todos los dispositivos de red en un archivo .txt (Hint. show running-config) y construya la tabla de direccionamiento de toda la topología de red (ejemplo Tabla 3).
![image](https://user-images.githubusercontent.com/98617073/197637456-135c3b7e-3b30-42f4-989a-175fb6ef7b29.png)

##
# Video
https://www.youtube.com/watch?v=dfu5NTRU7Cg
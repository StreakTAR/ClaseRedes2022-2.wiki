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

# Materiales:
Los materiales que se implementaron para este laboratorio fueron:
* 1 Pc.
* Cableado estructurado sala de redes. (workshop #4)
* Cisco Packet Tracer

# 1. Montaje en Cisco.
Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811.

![LAB3-I1.png](https://i.postimg.cc/TwfgY3HM/LAB3-I1.png)

Como podemos ver tenemos la topología fisica ya montada en el programa de simulación cisco packet tracer, como se nos fue indicado en la guía, donde se usaron 9 Pc's, 3 Switch CISCO Serie 2960 y un Router cisco 2811.


# 2. Cableado estructurado y división de redes para 254 cliente.
![LAB3-I2.png](https://i.postimg.cc/t4bxzTp1/LAB3-I2.png)
En la imágen adjunta podemos evidenciar el cableado estructurado en cisco packet tracer de la misma manera en la que se realizó en el workshop número 4.

## División de redes.
El administrador de red dispone el espacio de direcciones IP 190.30+9.0.0/16 . El administrador nos pide plantear una propuesta de división de redes para las subredes presentadas en la topología de red, teniendo en cuenta la información de red de la Tabla 1 y que cada VLAN requiere 254 clientes, dado esto se realiza el siguiente subneteo:

![LAB3-I4.png](https://i.postimg.cc/8zdw0KKk/LAB3-I4.png)

# 3. Tabla de la topología.
Una vez planteada la división en subredes, construya la tabla de direccionamiento de toda la topología de red, teniendo en cuenta la siguiente estructura:

![LAB3-I3.png](https://i.postimg.cc/Vk7XLwPd/LAB3-I3.png)

# 4. Configuración Switches y Routers.
Sé Realizo la configuración básica de los switches y router CISCO de acuerdo con el procedimiento o lista de pasos propuestos en las lecturas recomendadas. Asignamos manualmente a cada una de las interfaces de red las direcciones IP de acuerdo a la tabla de direccionamiento construida en el paso tres. A continuación hay un enlace a un documento para los pasos de configuración.
[https://we.tl/t-qELk54H6Xp](https://we.tl/t-qELk54H6Xp)

# 5. Verificar Asignaciones de IP.
¿Qué comando TCP/IP debe utilizar? ipconfig.

![LAB3-I7.png](https://i.postimg.cc/MKyBRx7s/LAB3-I7.png)

Así como la imagen se encuentra del mismo modo en la tabla del punto 3.


# 6. Crear y configurar VLANs.
Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 1.

![LAB3-I9.png](https://i.postimg.cc/8cmssR9T/LAB3-I9.png)
![LAB3-I10.png](https://i.postimg.cc/0QZLQrnL/LAB3-I10.png)
![LAB3-I11.png](https://i.postimg.cc/fRXpd857/LAB3-I11.png)

# 7. Verificar configuración VLANs.
Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar?
Para verificar la creación u la configuración de VLANs, el comando que se utiliza es **show vlan**.

![LAB3-I5.png](https://i.postimg.cc/76tZyJMs/LAB3-I5.png)

# 8. Configurar interVLANs.

¿En qué interface del router se debe configurar? ¿Cuántas subinterfaces se deben crear y configurar? ¿Qué protocolo de encapsulamiento se debe configurar?

![LAB3-I6.png](https://i.postimg.cc/XJtcYqnL/LAB3-I6.png)

El protocolo de encapsulamiento que se configuro fue el **dotlq** para cada subinterfaz, en donde se realizo en cinco subinterfaces como podemos ver, luego se deben crear primero en la interfaz fa0/1 que es la que conecta con los demás switchs.

# 9. Verificar conexión entre PCs con misma VLAN.
Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.

![image](https://user-images.githubusercontent.com/98617073/195968378-c433c519-61a3-4df4-a666-7273093c567e.png)

Si tienen conectividad con su puerta de enlace ya que estos pertenecen a la misma vlan, gracias a su numero de ip se puede realizar la conectividad, por lo tanto no pueden existir conectividad entre pc's pertenecientes a vlan distintas ya que cada una está dirigida a cada trabajo que se dio en la tabla.


# 10. Verificación Telnet.
Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router. ¿Qué comando TCP/IP debe utilizar? 
![LAB3-I14.png](https://i.postimg.cc/fR11P6q0/LAB3-I14.png)

# 11. Análisis gráfico.
Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer
<br><br>
![LAB-I12.png](https://i.postimg.cc/HnFJqYqy/LAB-I12.png)
<br><br>
Como podemos ver en las mismas vlan hay conexión
<br><br>
![LAB3-I13.png](https://i.postimg.cc/sDpSkS2f/LAB3-I13.png)
<br><br>
Aquí al probar con otras vlan, efectivamente son diferentes.


# 12. Video.
A continuación está el video explicativo del laboratorio.
<BR><BR>
https://youtu.be/9-nhjo4Wy6M
# Conclusiones.
Se evidencia el claro avance el curso al realizar los pasos de este laboratorio, puesto que pone a prueba los conocimientos adquiridos en antiguos workshops, laboratorios, y módulos de Networking Essentials de Netacad. Como fué el caso al realizar las configuraciónes de switches y routers, configuración de vlans, división de subredes, o cada una de las verificaciónes.

# Referencias.
Nuggets, C. B. T. [cbtnuggets]. (2019, febrero 8). MicroNugget: How to Select Subnet Sizes for VLANs. Youtube. https://www.youtube.com/watch?v=ghohva2uEJA.

Subnetting Examples. There are three types of subnetting examples I will show in this document: (s/f). Docplayer.net. Recuperado el 15 de octubre de 2022, de https://docplayer.net/6714465-Subnetting-examples-there-are-three-types-of-subnetting-examples-i-will-show-in-this-document.html.

Networking Essentials. Module Group 5  https://lms.netacad.com/course/view.php?id=1383638

Juan M. Aranda. Cisco Switch - Basic configuration.
Para el desarrollo de esta práctica emplee el cableado estructurado de la Sala de Redes (workshop#4). Construya una LAN en la sala de redes emulado en Cisco Packet Tracer, al igual simule y analice el trafico generado dentro de la LAN al diagnosticar la conectividad entre PC's y estos con su puerta de enlace (Gateway).

# Objetivos.
1. Recordar los conceptos relacionados con redes de área local (LAN).
2. Construir una LAN en la sala de redes emulado en CISCO Packet Tracer.
3. Realizar tareas de configuración básica de dispositivos de red switch LAN y router CISCO.
4. Configurar VLAN y el protocolo Spanning Tree (STP, 802.1D) en switches CISCO.
5. Simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway).
6. Sustentar los resultados obtenidos en la práctica por medio de un video.
# Procedimiento, Resultado y Análisis.
## Materiales

● 1 PC.

● Cableado estructurado Sala de redes

● Cisco Packet Tracer.

## Montaje de la topología lógica en la sala de redes emulada CISCO Packet Tracer.
<img width="545" alt="Captura de Pantalla 2022-09-26 a la(s) 10 24 05 p m" src="https://user-images.githubusercontent.com/98617073/192424760-de08a225-b0b1-4891-bbdf-efa7a3647f6c.png">

## Realice la configuración básica de los switches y router CISCO 
Asigne manualmente a cada una de las interfaces de red las direcciones IP mostradas en la Tabla
![image](https://user-images.githubusercontent.com/98617073/192425164-6806f7a4-092f-46c0-95db-4bb0b4a019e6.png)

### Configuración de los switches.
![image](https://user-images.githubusercontent.com/98617073/192426037-c67b2186-bcf3-489e-ad15-4d1bace06c1c.png)

### Configuración de el router.
Para configurar nuestro router primero es necesario conectar un portátil al puerto de consola del dispositivo, abrimos la pestaña "Laptop" haciendo clic sobre ella, vamos a la pestaña "Escritorio" y abrimos la pestaña "Terminal", en este usamos el comando enable para entrar al modo EXEC privilegiado que nos permite usar comandos de control, configuración y administración de dispositivos, de aquí usamos el comando configure terminal, ya dentro de la configuración usamos el comando hostname seguido del nombre de nuestro elección, luego usamos la interfaz de comando seguida de la interfaz para configurar, luego escribimos la dirección IP del comando seguida de la IP del enrutador y su máscara de subred. Finalmente, usamos el comando no shutdown para activar la interfaz recién configurada.


## Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

### Para saber la IP de la interfaz que estamos usando, tenemos que recurrir a este comando: show ip interface [type number] [brief] [vrf vrf-name].
![image](https://user-images.githubusercontent.com/98617073/192431505-0fe90bea-0756-4373-aade-debe353b2984.png)

## Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 2.
![image](https://user-images.githubusercontent.com/98617073/192427808-80ef64bd-32d6-418e-9a62-2a1a78e635c4.png)

### Añadir la Vlan de Tesorería
<img width="984" alt="Captura de Pantalla 2022-09-26 a la(s) 10 57 25 p m" src="https://user-images.githubusercontent.com/98617073/192428708-f88054f5-1996-4c2f-8f5f-c8ac7d843a2d.png">

### Añadir la Vlan de Marketing
<img width="845" alt="Captura de Pantalla 2022-09-26 a la(s) 10 59 17 p m" src="https://user-images.githubusercontent.com/98617073/192428793-d4ff3fd6-a023-44ee-bfe4-ed573ca5330e.png">

### Añadir la Vlan de Tecnología
<img width="884" alt="Captura de Pantalla 2022-09-26 a la(s) 10 59 54 p m" src="https://user-images.githubusercontent.com/98617073/192428856-55be5825-4917-462b-a82d-e5243287fd0f.png">

### Añadir la Vlan de Enlaces troncales 802.1q (VLAN 99 nativa)
<img width="783" alt="Captura de Pantalla 2022-09-26 a la(s) 11 00 40 p m" src="https://user-images.githubusercontent.com/98617073/192428941-dca6aaf1-fa60-40d9-9a75-fa930ff94e6c.png">

## Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.

### Seleccione el comando SW1>habilitar para ingresar al modo privilegiado. Luego, use el comando SW1#show vlan para mostrar estas VLAN creadas en la pantalla.

## Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.
### Enviar paquetes con la función que nos ofrece Cisco Packet Tracer.
![image](https://user-images.githubusercontent.com/98617073/192426835-2b8c7ddd-dcbc-4e5f-b9c1-4293c99b659c.png)

### Realizar la prueba del pc 0 al pc3.
![image](https://user-images.githubusercontent.com/98617073/192427013-4c30e77d-bed9-44b0-ba05-ef6f23d9c485.png)

### Comprobar los resultados donde se puede ver que el tramo llega exitosamente.
![image](https://user-images.githubusercontent.com/98617073/192427151-46d43bd5-9c19-4626-ae94-7868a69a0711.png)

### Realizar una segunda comprobación con otro pc que tenga una vlan diferente que en este caso es el pc4.
![image](https://user-images.githubusercontent.com/98617073/192427348-3a3e7827-08ab-49bf-8028-437aa9e92829.png)

### Verificar que el envío se pierde porque el pc0 no puede transmitir a una vlan distinta de la suya.
![image](https://user-images.githubusercontent.com/98617073/192427533-0b889f4f-a6a9-4502-b656-ed512ea06f99.png)

## Si en el punto 6 encuentra problema(s) de conectividad, proponga y configure una solución al problema(s) identificado(s). Realice nuevamente las pruebas de conectividad para verificar su configuración. Capture la verificación realizada.

### No hubo ningún error en el punto anterior.


## Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.
Para poder configurar de manera correcta el Spanning-Tree Protocol. Se necesita tener ya establecidos los diferentes Vlan del ejercicio de esta maner procedemos a usar el siguiente comando "spanning-tree Vlan (Numero de Vlan) root primary" de esta manera se establece el switch que sera el puente raiz.
<br><br>
De esta manera al tener 3 Switch diferentes se podría establecer de igual manera un numero identificativo para cada switch el cual daria la prioridaad y así obtener un puente raiz.
![image](https://user-images.githubusercontent.com/110574054/192587986-a69038e8-8303-4312-9400-dca3190dddfc.png)

## Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
En este caso se debe entrar al CLI del switch para poder configurar el telnet y que puedan enviar los datos sin ningún problema y con una contraseña.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/192589396-b1b16540-e014-47fd-8aee-c3d6232bf711.png)
<br><br>
De esta manera se procede a usar el comando en el command prompt de la siguiente manera:
<br><br>
"telnet (numero de la ip a donde se quiere hacer el telnet)"
<br><br>
Como por ejemplo:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/192590339-c6083a67-82b8-426b-a44e-dbac978940b3.png)

# Video
https://youtu.be/rAOkCNwR4js
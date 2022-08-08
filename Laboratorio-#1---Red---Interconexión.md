¿Cómo permitir que Juanita Pérez y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares, utilizando una red y comunicación de datos?

## Paso 1 (Construir la tipología)
En este laboratorio se usara la aplicación descargable de Cisco Packet Tracer (CPT). De esta manera se hará uso de los dispositivos como: PC, Laptop, Home Router, Cable Modem, PT-Cloud y Server todo esto conectado correctamente para hacer la simulación de manera correcta.
<br><br>
### Primera Parte (Escoger los dispositivos)
Al abrir CPT vaya a la esquina inferior izquierda en donde encontrara los diferentes dispositivos para colocar en su espacio de trabajo como puede ver a continuación:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183511495-44e0af8c-bb12-4bc2-8e2e-0a0b2a392798.png)
<br><br>
A continuación, seleccione la opción [End Devices] y escoja los dispositivos PC, Laptop y Server: 
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183512876-c9dca01a-2c76-4dd9-9073-cbff9d762e0b.png)
<br><br>
Para seleccionar el Cable Modem y la PT-Cloud vaya a la opción [Network Devices] y posteriormente [WAN Emulation]:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183514320-965568af-53aa-4d64-821a-6309304ff418.png)
<br><br>
Y finalmente para escoger el Home Router seleccione la opción [Network Devices] y posteriormente [Wireless Devices]:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183514695-43329529-b8e1-4146-ae0f-f18df401e4d6.png)
<br><br>
Su espacio de trabajo tuvo que quedar algo parecido a lo siguiente:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183515379-5dbc503b-3dc2-4d47-ac94-4e10ec1438a7.png)
<br><br>
### Segunda Parte (Conexión De Cables Entre Dispositivos)
Para finalizar este paso continuaremos a conectar los dispositivos. Para escoger el cable correspondiente iremos a la misma parte inferior izquierda y escogeremos la opción [Connections]:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183518338-5b5eca23-4877-40cb-a070-cc41d149d99f.png)
<br><br>
La "PC0" necesitará un cable "Copper Straight-Through" para conectarse al enrutador inalámbrico. Seleccione el cable "Copper Straight-Through" en el cuadro de selección de dispositivos, conéctelo a la interfaz "FastEthernet0" de la "PC0" y a la interfaz "Ethernet 1" del "Wireless Router0".
<br><br>
El "Wireless Router0" necesitará un cable "Copper Straight-Through" para conectarse al "Cable Modem0". Seleccione el cable "Copper Straight-Through" en el cuadro de selección de dispositivo, conéctelo a la interfaz de Internet del "Wireless Router0" y la interfaz del "Port1" del "Cable Modem0".
<br><br>
El "Cable Modem0" necesitará un cable "coaxial" para conectarse a la "Cloud0". Seleccione el cable "coaxial" en el cuadro de selección de dispositivo y conéctelo a la interfaz del "Port0" del módem por cable y la interfaz "coaxial" de "Cloud0".
<br><br>
La "Cloud0" necesitará un cable "Copper Straight-Through" para conectarse al "Server0". Seleccione el cable "Copper Straight-Through" en el cuadro de selección de dispositivos, conéctelo a la interfaz "Ethernet" de la "Cloud0" y la interfaz "FastEthernet0" del "Server0".
<br><br>
Finalmente su espacio de trabajo se vera de la siguiente manera:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183520929-2552b884-fd61-43be-805d-8f9579282b04.png)
<br><br>






¿Cómo permitir que Juanita Pérez y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares, utilizando una red y comunicación de datos?

# Paso 1 (Construir la tipología)
En este laboratorio se usara la aplicación descargable de Cisco Packet Tracer (CPT). De esta manera se hará uso de los dispositivos como: PC, Laptop, Home Router, Cable Modem, PT-Cloud y Server todo esto conectado correctamente para hacer la simulación de manera correcta.
<br><br>
## Primera Parte (Escoger los dispositivos)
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
## Segunda Parte (Conexión De Cables Entre Dispositivos)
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
# Paso 2 (Configurar los [Network Devices])
En este paso procederemos a configurar los dispositivos para que estos puedan acceder correctamente a internet y tengan su respectiva IP.
<br><br>
## Primera Parte (Configurar "Wireless router0")
Empezaremos creando la red inalámbrica. De este modo aquellos dispositivos que tengan una tarjeta de red inalámbrica se podrán conectar a internet.
<br><br>
Haga clic en el icono del "Wireless Router0" en su espacio de trabajo para abrir la ventana de configuración del dispositivo.
<br><br>
En la ventana de configuración del dispositivo, haga clic en la pestaña "GUI" en la parte superior izquierda para ver las opciones de configuración del "Wireless Router0".
<br><br>
A continuación, haga clic en la pestaña "Wireless" en la GUI para ver la configuración inalámbrica. Para una configuración mas sencilla desactive las otras dos redes de 5Ghz. Al tenerlas desactivadas cambie el nombre de la red 2.4Ghz (SSID), escriba el nombre que desee. Para guardar sus cambios vaya al final de la pagina y oprima el botón "Save Settings".
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183523585-021753e8-cbdf-4b4f-b534-6c60333ed75d.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183523365-c67ac01c-2cd9-4228-89d5-d4eb45bc42e9.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183523407-c02a96d4-5863-4483-9af7-ec40d25bf7c0.png)
<br><br>
Luego para configurar la conexión a internet en el "Wireless Router0":
<br><br>
Haga clic en la pestaña "Setup" en la GUI del "Wireless Router0".
<br><br>
En la "DHCP Server Settings", verifique que el botón "Enabled" esté seleccionado y configure la dirección "Static DNS 1" como 208.67.220.220 como se muestra en la siguiente imagen, para guardar los cambios vaya al final de la pagina y oprima el botón "Save Settings".
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183524958-d3e19354-a051-435b-a266-d28a5d9cee8a.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183525111-341c7541-8f05-4dbb-aba5-27bf06df2741.png)
<br><br>
## Segunda Parte (Configurar la "Laptop0")
En esta parte configuraremos la "Laptop0" para que pueda acceder inalámbricamente al "Wireless Router0".
<br><br>
Haga clic en el icono de la "Laptop0", en las ventanas de configuración de la "Laptop0", seleccione la pestaña "Physical".
<br><br>
En la pestaña "Physical", deberá quitar el módulo de Ethernet y reemplazarlo con el módulo inalámbrico "WPC300N".
<br><br>
Para hacer esto, primero apague la "Laptop0" haciendo clic en el botón de encendido en el costado izquierdo de la "Laptop0". Luego quite el módulo de Ethernet actualmente instalado haciendo clic en el modulo y arrastrándolo al panel "Modules" a la izquierda de la ventana de la "Laptop0". Luego, instale el módulo Wireless WPC300N haciendo clic en él y arrastrándolo al puerto del módulo vacío en el costado de la "Laptop0". Vuelva a encender la computadora portátil haciendo clic nuevamente en el botón de encendido de la "Laptop0".
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183526464-890228ae-d575-4b17-a3c7-49f732230468.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183526520-cb6484f1-9780-4e1d-ac18-b0e33a5f9a7a.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183526576-f3b05dde-bb04-4f26-9e96-5f767353e860.png)
<br><br>
Con el módulo inalámbrico instalado, la siguiente tarea es conectar la computadora portátil a la red inalámbrica.
<br><br>
Haga clic en la pestaña "Desktop" en la parte superior de la ventana de configuración de la "Laptop0" y seleccione el icono "PC Wireless".
<br><br>
Una vez que la configuración del "Wireless-N" esté visible, seleccione la pestaña "Connect". La red inalámbrica "Casa 2.4Ghz" debe estar visible en la lista de redes inalámbricas como se muestra en la imagen.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183527227-4699f1cf-34fd-4f3f-bb98-ac64c0a2ee43.png)
<br><br>
Seleccione la red y haga clic en la pestaña "Connect" que se encuentra debajo de "Site Information".
<br><br>
Su espacio de trabajo ahora se ve de la siguiente manera:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183527689-7005b412-13fd-4b07-9543-57afe3716102.png)
<br><br>
## Tercera Parte (Configurar "PC0")
Seguiremos con la configuración alámbrica del "PC0" para que este pueda recibir su DHCP y posteriormente tener su dirección IP.
<br><br>
Haga clic en el ícono de "PC0" y seleccione la pestaña "Desktop" y luego el ícono de "IP Configuration".
<br><br>
En la ventana "IP Configuration", seleccione el botón "DCHP" como se muestra en la imagen para que la "PC0" use DCHP para recibir una dirección IPv4 del "Wireless Router0". Cierre la ventana de "IP Configuration".
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183528499-c586e2de-bc62-4f32-ab8e-3c2a77c687aa.png)
<br><br>
Haga clic en el icono "Command Prompt". Verifique que la PC haya recibido una dirección IPv4 emitiendo el comando "ipconfig" desde "Command", como se muestra en la imagen. La "PC0" debe recibir una dirección IPv4 en el rango 192.168.0.x.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183528963-80d97e01-5c0c-4105-8fbd-81b265e491ce.png)
<br><br>
## Cuarta Parte (Configurar "Cloud0")
Haga clic en el ícono "Cloud0" y luego haga clic en la pestaña "Physical". El dispositivo necesitará un módulo que aún no está instalado. El PT-CLOUD-NM-1CFE que es para una conexión de cable Ethernet. Apague el dispositivo haciendo clic en el botón de encendido y arrastre el módulo a un puerto de módulo vacío y luego vuelva a encender el dispositivo.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183530985-e933fa38-2b6f-476d-afc1-789755c4ca57.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183531023-db622acb-b51e-4d55-b76f-432df6e78ceb.png)
<br><br>
Luego, habrá que identificar los puertos de "Origen" y "Destino".
<br><br>
Haga clic en la pestaña "Config" en la ventana de "Cloud0". Luego, Haga clic en "Ethernet" ubicado debajo de "INTERFACE" en el panel izquierdo. En la ventana de configuración de "Ethernet", seleccione "Cable" como Red de proveedor, como se muestra en la imagen.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183531995-a1ede9c4-fc47-4e57-87fd-ba4ec320cefb.png)
<br><br>
En el panel izquierdo, haga clic en "Cable" el cual queda debajo de la pestaña "CONNECTIONS". En el primer cuadro desplegable, elija "Coaxial7" y en el segundo cuadro desplegable, elija "Ethernet6". A continuación, haga clic en el botón "Add" para agregarlos como puerto de origen y puerto de destino, como se muestra en la siguiente imagen. 
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183532054-56cc3e0f-b794-4fb1-ad1a-ce589c1d5299.png)
## Quinta Parte (Configuración "Server0")
Configuraremos "Server0" como un servidor DHCP.
<br><br>
Haga clic en el icono "Server0" y seleccione la pestaña "Services". Seleccione "DHCP" de la lista de "SERVICES" en el panel izquierdo.
<br><br>
En la ventana de configuración de "DHCP", configure un "DHCP" como se muestra en la imagen con los siguientes ajustes.
<br><br>
** Haga clic en "On" para activar el servicio DCHP.
<br>
** Pool Name: DHCPpool
<br>
** Default Gateway: 208.67.220.220
<br>
** DNS Server: 208.67.220.220
<br>
** Starting IP Adress: 208.67.220.1
<br>
** Subnet Mask: 255.255.255.0
<br>
** Maximum Number of Users: 50
<br><br>
Haga clic en "Add" para guardar el "DHCP".
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183534513-62306653-0ad6-47ee-9408-9e9894896a58.png)
<br><br>
Configure "Server0" como un servidor DNS para proporcionar un nombre de dominio para la resolución de direcciones IPv4. En la pestaña "Services", seleccione DNS desde la lista "SERVICES" en el panel izquierdo.
<br><br>
Configure el servicio DNS usando los siguientes ajustes como se muestra en la imagen.
<br><br>
** Haga clic en "On" para activar el servicio DNS.
<br>
** Name: Cisco.com
<br>
** Type: A Record
<br>
** Address: 208.67.220.220
<br><br>
Haga clic en "Add" para guardar el "DNS".
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183536010-b4a752db-9342-48c1-918d-d084e174400c.png)
<br><br>
Configure los "Global Settings" del "Server0"
<br><br>
Seleccione la pestaña "Config". Luego, haga clic en "Settings" en el panel izquierdo. Configure los "Global Settings" del servidor de la siguiente manera:
<br><br>
** Seleccione el botón "Static" en la seccion "Gateway/DNS IPv4".
<br>
** Gateway: 208.67.220.1
<br>
** DNS Server: 208.67.220.220
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183536731-8dba2a3e-a920-4529-b1d9-b03eb8007d9a.png)
<br><br>
Configure los ajustes de "FastEthernet0 Interface" del "Server0".
<br><br>
Haga clic en "FastEthernet0" en el panel izquierdo de la pestaña "Config". Configure los ajustes de la interfaz "FastEthernet0" del "Server0" de la siguiente manera:
<br><br>
** Seleccione "Estatic" en la seccion "IP Configuration"
<br>
** IP Adress: 208.67.220.220
<br>
** Subnet Mask: 255.255.255.0
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183537341-3b4e3433-1bc1-4777-a928-48b9363b9fe6.png)
<br><br>
# Paso 3 (Verifique Conectividad)
En este ultimo paso se comprobara la conexión a internet en "PC0". Primero se refrescaran los ajustes anteriores del IPv4 sobre "PC0".
<br><br>
Verifique que la "PC0" esté recibiendo la configuración de IPv4 proveniente de DHCP.
<br><br>
Haga clic en la "PC0", luego seleccione la pestaña "Desktop" de la ventana de configuración de la PC.
<br><br>
Haga clic en "Command Prompt".
<br><br>
En el "Command Prompt", actualice la configuración de IP emitiendo los comandos ipconfig /release y luego ipconfig /renew. El resultado debe mostrar que la "PC0" tiene una dirección IP en el rango 192.168.0.x, una máscara de subred, una puerta de enlace predeterminada y una dirección de servidor DNS como se muestra en la imagen.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183539392-f9d8d48e-fa8b-4f34-b986-8eacbbdc4114.png)
<br><br>
Ahora pruebe la conexión desde "Server0" hacia "PC0".
<br><br>
Desde el "Command Prompt" emita el comando ping Cisco.com. El ping puede tardar unos segundos en volver. Se deben recibir cuatro respuestas como se muestra en la imagen.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183539674-ce56d4f9-9eab-4fe9-a5bc-f76f5c897f2c.png)
<br><br>
# Paso 4 (Cambiar Nombre Y Crear Clusters)[Opcional]
En este paso aunque no es obligatorio, si desea ser mas organizado y diferenciar los dispositivos de una mejor manera, se lo recomendamos.
<br><br>
## Primera Parte (Cambiar nombre)
Para cambiar el nombre simplemente coloque el cursor sobre el nombre del dispositivo y posteriormente haga doble clic sobre el mismo. Luego, coloque el nombre que desee sobre el dispositivo.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183540302-55c6f23f-f8fd-40ae-b597-4b21e469ba28.png)
<br><br>
## Segunda Parte (Crear Clusters)
Para crear un cluster, deje oprimido el cursor y pase por encima de los dispositivos en los cuales quiere agregar el cluster. Debe Aparecer un rectangulo de la siguiente forma:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183540524-ecadabaf-d481-497b-a8eb-aa72f4f48e16.png)
<br><br>
Luego, en la esquina superior derecha, encontrara una cuadrado el cual tiene dentro una nube. Haga clic en ese botón. Aparecerá una nube del siguiente modo:
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183540782-97a87c32-0512-4c83-a603-6a85255b0958.png)
<br><br>
Finalmente obtendrá dos nubes de la siguiente manera, de forma mas organizada y al hacer doble clic sobre ellas encontrara sus dispositivos.
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183541000-955fedae-808d-4800-96f7-27a0af7e55a2.png)
<br><br>
![image](https://user-images.githubusercontent.com/110574054/183541109-a95ba1fc-5c0c-4c94-9eda-ec927f332f0c.png)
<br><br>
# Desafios y Conclusiones
<br><br>
Como desafío se nos presento principalmente sobre como hacer que el servidor funcione correctamente y nos conecte a la pagina de cisco.com, revisamos diferentes tutoriales para ver como se podría conectar para que los equipos entren fácilmente a la pagina. Al final luego de investigar y ver diferentes tutoriales logramos conectar el servidor para que nos diera correctamente el redireccionamiento hacia la pagina.
<br><br>
Otro reto que no sabíamos realmente sobre como hacerlo, fue aprender a usar un poco GitHub para crear la wiki. No estábamos seguro sobre que formato se debía hacer o sobre que estructura hacerlo, al final decidimos que una guía con todas las explicaciones seria lo mas optimo para aquellos que podrían necesitar este laboratorio y también aquellos que por curiosidad se pasan por la wiki.
<br><br>
En conclusión, creemos que gracias a los cursos de Cisco Packet Tracer se nos facilito de gran manera realizar este laboratorio, ya que, sabíamos cuales eran los dispositivos necesario, los cables necesarios y así como la configuración para poder conectar los dispositivos de manera correcta.
<br><br>
# Video Explicativo
https://www.youtube.com/watch?v=jJAyPO7aE4E
<br><br>
# Referencias
* "Cisco Skills for All". https://skillsforall.com/dashboard (accedido el 9 de agosto de 2022).
* Altatec Seguridad. Como Configurar Servidor Web en Packet Tracer 2020. (5 de octubre de 2019). Accedido el 9 de agosto de 2022. [Video en línea]. Disponible: https://www.youtube.com/watch?v=xkLK7MWUIgQ
* eclassvirtual. Configuración de un servidor en Cisco Packet Tracer. (8 de junio de 2016). Accedido el 9 de agosto de 2022. [Video en línea]. Disponible: https://www.youtube.com/watch?v=Uoalw36ohbA

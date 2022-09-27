# Cableado Estructurado - LANs

En este laboratorio se busca fortalecer y poner a prueba los conocimientos adquiridos en clase creando una red de área local (LAN) desde la sala de redes emulada en CISCO Packet Tracer. En adición se buscara realizar la configuración básica de dispositivos de red en este caso switch LAN y router CISCO y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway).

## Procedimiento:

### 1. Montaje de la topología:

**Topología lógica:**
![image](https://user-images.githubusercontent.com/84819474/192412483-e807e086-5389-4e5b-ba9e-c7a8084899bf.png)

**Topología Física:**
![image](https://user-images.githubusercontent.com/84819474/192412687-07714bff-bc4e-4749-afb7-ccf92576c7e8.png)

**Armario de Cableado:**
![image](https://user-images.githubusercontent.com/84819474/192412730-be99afe5-ee5e-41af-861d-7599eac60cb5.png)

### 2. Configuración básica Switches y Router

Para empezar la configuración básica, entramos al modo privilegiado con el comando “enable” en el CLI de cada switch y del router. Para entrar al modo de configuración, usamos el comando “configure terminal”.

#### Hostname

Utilizamos el comando ‘hostname [name]’, donde [name] lo reemplazamos por el hostname que le queremos dar al switch o router. Siendo en este caso: S1, S2 y S3 para los switches y R1 para el router.

#### Console password

Para configurar la contraseña de consola, usamos los comandos ‘line console 0’ para entrar a la configuración de línea de consola y ‘password [password]’, donde en este caso [password] lo reemplazamos por ‘cisco123’ para agregar la contraseña de la consola. Finalmente usamos el comano ‘login’ para requerir el inicio de sesión.

#### Telnet password

Usamos los comandos ‘line vty 0 15’ para entrar al modo de configuración del vty, ‘password [contraseña]’, donde [contraseña] lo reemplazamos por la contraseña que queramos agregar al vty, (en este caso ‘cisco123’) y el comando ‘login’ para requerir el inicio de sesión.

#### Enable password

Para configurar la contraseña de modo privilegiado, usamos el comando ‘enable secret [password]’ donde [password] lo reemplazamos por ‘cisco123’.

#### IP address

Usamos el comandos ‘interface vlan [number]’ donde [number] lo reemplazamos por el número de la interfaz VLAN. Luego usamos el comando ‘ip address [address] [mask]’ donde [address] y [mask] lo reemplazamos por la dirección IP y subnet mask indicadas en la Tabla 1 de la guía respectivamente.

#### Default gateway

Usamos el comando ‘ip default-gateway [address]’ donde [address] lo reemplazamos por las direcciones indicadas en la Tabla 1 de la guía.

#### Shutdown

Para activar la interface usamos el comando ‘interface vlan [number]’ seguido por el comando ‘no shutdown’.

#### Logon Banner

Podemos configurar el mensaje mostrado al entrar al CLI de cada dispositivo mediante el  comando ‘banner motd [message]’, donde [message] lo reemplazaremos por el mensaje que queremos mostrar.

#### Saving configurations

Finalmente, guardaremos las configuraciones mediante el comando ‘copy running-config startup-config’.

### 3. Verifique las direcciones IP a cada una de las interfaces NIC de los PCs. 

Primero que nada podemos verificarlas desde el dispositivo al que se encuentran conectados en este caso los PC's, para verificar las configuraciones que realizamos en los Switches, estos deben ser habilitado como se muestra en [1] con la contraseña "cisco123" y el código:

![image](https://user-images.githubusercontent.com/84819474/192398456-19085dff-f17b-473d-bb35-ad691478010a.png)

Posteriormente haremos uso de la guía [2] y con el comando #show ip interface brief para confirmar los puertos que están activados:

![image](https://user-images.githubusercontent.com/84819474/192411001-22d0bb9d-fc0f-409c-b7d0-fe249b50232d.png)

En caso de que queramos consultar el estado de una dirección IP en particular podemos usar #tracerout y #ping, como nen este caso que desde el Switch1 buscamos conectividad con PC1: 

![image](https://user-images.githubusercontent.com/84819474/192411609-81e873e5-664d-4065-97f9-9bb68299c0a5.png)

### 4. Configuración VLANs

Para configurar las VLANs podemos seguir los siguientes pasos desde el CLI de cada switch.

#### Desactivar todos los puertos de los switches

interface range fa0/1-24

shutdown

interface range gi0/1-2

shutdown

#### Reactivar el puerto activo en el modo de acceso

interface fa0/6

switchport mode access

no shutdown

interface fa0/13

switchport mode access

no shutdown

#### Configurar enlaces troncales y la VLAN nativa

interface range fa0/1-5

switchport mode trunk

switchport trunk native vlan 99

no shutdown

#### Crear VLANs

vlan 10

name Tesoreria

vlan 15

name Marketing

vlan 30

name Tecnologia

vlan 99

name VLAN0099

#### Asignar puertos del switch a las VLANs

interface range fa0/6-9

switchport access vlan 30

interface range fa0/10-12

switchport access vlan 15

interface range fa0/13-24

switchport access vlan 10

end

#### Configurar la dirección de interfaz de administración

interface vlan99

ip address 10.1.99.2 255.255.255.0

no shutdown

### 5. Verificar la creación y configuración de las VLANs

Volvemos a habilitar el Switch de la misma forma que en el paso 3 teniendo en cuenta [1]. Una vez habilitada y según el procedimiento en [3] utilizaremos el comando “show vlan” para verificar el estado de las redes:

![image](https://user-images.githubusercontent.com/84819474/192398438-fb432465-0abf-49fd-90c4-ac60d16e5bdc.png)

### 6. Verificar conectividad entre PCs en la misma VLAN

Para verificar la conectividad entre PCs pertenecientes a la misma VLAN podemos hacerlo desde el cmd de uno de los computadores y hacer un ping a otro dentro de la misma VLAN conociendo su IP.

En este caso intentamos verificar conexión desde el PC3 al PC6 que se encuentran en la VLAN 10.

![image](https://user-images.githubusercontent.com/99001433/192425592-72b7d846-fe80-49bd-968b-f9daf484c900.png)

Como podemos ver, la prueba de conexión entre los pcs se realizó con éxito.

### 7. Como podemos ver en el punto anterior, la prueba de conexión se realizó con éxito, lo que significa que no es necesario hacer ningún ajuste adicional a la configuración.

### 8. Verificar que el STP esté configurado

Para verificar que el Spanning Tree Protocol esté configurado, podemos ingresar al CLI de cualquier switch (en este caso el S1) y ejecutamos el comando ‘show spanning-tree’.

Podemos ver que muestra el funcionamiento del STP para cada una de las VLAN, como se puede ver a continuación:

#### VLAN 1

![image](https://user-images.githubusercontent.com/99001433/192427039-b2f2420b-34e6-48ae-afb7-9b03fc6e450c.png)

#### VLAN 10

![image](https://user-images.githubusercontent.com/99001433/192427084-7b80940d-d822-4fc4-b7be-4c511a9789d2.png)

#### VLAN 15

![image](https://user-images.githubusercontent.com/99001433/192427127-47a60795-abcc-4a53-8977-cdbee6b36a7c.png)

#### VLAN 30

![image](https://user-images.githubusercontent.com/99001433/192427165-8c51e47d-337d-45fd-aa4c-f3423c2737b6.png)

#### VLAN 99

![image](https://user-images.githubusercontent.com/99001433/192427201-b0b47daf-2108-4833-a71e-348a6584ffd7.png)

Podemos ver que finalmente el switch elegido como puente raíz fue el que tiene como dirección 0001.4217.5157 debido a que este tiene dirección MAC inferior.

### 9. Verificar el Telnet desde un PC a los demás switches y al router R1

Para este paso necesitamos entrar a command prompt desde cualquier PC de la red. Desde ahí hacemos ping al dispositivo que deseemos para confirmar que nuestro PC lo detecta y posteriormente utilizamos el comando telnet y la dirección IP del dispositivo que queremos controlar a distancia. dependiendo si es un Switch [4] o un Router [5]:


**Switch 1:**

![image](https://user-images.githubusercontent.com/84819474/192414917-495454ad-6b9f-4b25-ae2c-848d2dab67ff.png)


**Switch 2:**

![image](https://user-images.githubusercontent.com/84819474/192415153-7a894c99-a463-4a8a-a93f-15d2804682c5.png)


**Switch 3:**

![image](https://user-images.githubusercontent.com/84819474/192415291-1a0898da-bb95-4ba3-b014-a02ef331f888.png)


**Router 1:**

![image](https://user-images.githubusercontent.com/84819474/192415880-70701c6e-9948-439a-99da-c8c0658b19d1.png)

Debemos tener en cuenta que en el caso de los Router podemos usar cualquiera de sus direcciones IP disponibles para realizar el telnet. Adicionalmente y de manera opcional se podemos hacer el User Access Verification para comprobar como podemos controlar tranto los Switches como el Router a distancia.

![image](https://user-images.githubusercontent.com/84819474/192416302-507cd844-cc69-4890-b4f3-ff0364fd96f7.png)

### 10. Analizar tráfico

Para analizar el tráfico generado en la LAN al verificar la conectividad entre dos PCs, en este caso desde el cmd del PC3 que se encuentra en la VLAN 10 hacemos un ping al PC6 que pertenece a la misma VLAN con una dirección IP 10.1.10.17 y analizamos el tráfico mediante la herramienta de simulación de Packet Tracer.

![image](https://user-images.githubusercontent.com/99001433/192434872-8632ccfa-89a9-4b5c-9664-47a1f7c65282.png)

![image](https://user-images.githubusercontent.com/99001433/192435103-c1b9a3c6-0d18-40b6-91b0-470b6f8b2139.png)

Podemos ver que a los 0.033 segundos el paquete es recibido por el PC6.

![image](https://user-images.githubusercontent.com/99001433/192435266-94c44060-d94e-446d-a234-e2350fcc5b92.png)

Finalmente vemos como para el primer paquete enviado con el comando ping, su respuesta llega al PC3 donde es ejecutado el comando en 0.044 segundos.

## Análisis:

A lo largo del desarrollo del laboratorio nos encontramos con varias dificultades, una parte de ellas fue debido a desconocimiento por lo que tuvimos que consultar en repetidas ocasiones los links en las referencias. Sin embargo, mientras hacíamos la simulación en Packet Tracer nos tropezamos con varios problemas.
La primera fue que al hacer la configuración básica algunas veces nos saltamos pequeños pasos por accidente lo que provocaba que más adelante las Vlan no funcionaran de manera correcta o que directamente no o hicieran. Otra dificultad estuvo en todo el apartado de telnet debido a que había que hacerlo en cada dispositivo, especialmente en los Switch y Router debido a que el telnet dejaba de funcionar por momentos y por ultimo siempre estar pendientes de los puertos y revisar cuidadosamente las conexiones de los Switches y PC’s.

## Conclusión:

Según lo visto en el laboratorio, podemos concluir que las vlan o subredes son realmente útiles. Es un método fácil que nos permite trasladar y agregar fácilmente estaciones de trabajo en la red local. Además, una de sus mayores ventajas es que nos permite hacer cambios en la configuración de manera fácil y rápida a demás de controlar el trafico de red, lo que a su vez mejor exponencialmente la seguridad de la red.

## Referencias:

[1] Redes Help. “Configuración de VLAN”. CCNA desde Cero. https://ccnadesdecero.es/configuracion-vlan/ (Accedido: Sept. 23, 2022).

[2] Giret. "Uso del comando show ip interface brief". ufps.edu. http://giret.ufps.edu.co/cisco/modulos/5.0/m1/course/module11/11.3.4.4/11.3.4.4.html (Accedido: Sept. 27, 2022)

[3] R. Prieto Fernández. “Configuración de VLANs en Packet Tracer”. raulprietofernandez.net. https://www.raulprietofernandez.net/blog/packet-tracer/configuracion-de-vlans-en-packet-tracer (Accedido: Sept. 23, 2022).

[4] CodeStack. Youtube. _04 - Conexión Vía Telnet a un Switch [Packet Tracer 7.0 - Español]_. (Sept. 17, 2016). Accedido: Sept. 25, 2022. [Video en línea]. Disponible en: https://www.youtube.com/watch?v=WSEXZ-CCR_U

[5] CodeStack. Youtube. _11 - Conexión a un Router Vía Telnet [Packet Tracer 7.0 - Español]_. (Sept. 21, 2016). Accedido: Sept. 25, 2022. [Video en línea]. Disponible en: https://www.youtube.com/watch?v=SD3e7cLgxEg



#  1. Metodología 

## Montaje:
Para la elaboración de este proyecto se siguió utilizando la topología anteriormente trabajada y desde ese punto se elaboró el resto del montaje. Para la primera sección designada como "campus" se utilizaron 12 PCs, 4 switches, un servidor y un router los cuales fueron posicionados siguiendo la imagen establecida en la guía, que en este caso es una topología en forma de árbol. En modo fisico se conectaron 4 PCs a cada switch (uno de ellos conectado al servidor), que a su vez se conectaron al switch sobrante y este se conectó al router, despues de esto se procedió a hacer el cableado estructurado. El siguiente paso fue realizar el procedimiento de subneteo de esta sección y crear las VLANs y activar el protocolo DHCP para que las IP fueran asignadas de forma dinámica. 

**Subneteo campus**

![image](https://user-images.githubusercontent.com/78554835/199609730-b3fc17bc-458e-4e69-919f-c0bbe9c63b7a.png)

![image](https://user-images.githubusercontent.com/78554835/199668765-e4d8fef6-b31c-495e-bd55-b44596d2b5e6.png)

Se realizó la configuración basica de los switches y routers, se asignarión las IP y se verificó este procedimiento al igual que la existencia de las VLANs. 
Para continuar se agregaron dos routers adicionales como parte central de la topología conectados por cable serial para lo que se tuvo que configurar el protocolo RIPv2, el cual se utiliza para intercambio de información de direcciones IP en tablas de enturamiento. Para esto añadimos los comandos necesarios en la consola de los tres routers. 

Para la configuración de la red WAN se utilizó uno de los routers adicionales como proveedor de internet asignandole la IP establecida luego del proceso de subneteo:

**Subneteo WAN**

![image](https://user-images.githubusercontent.com/78554835/199642075-95bb5dd3-c319-4015-a9b8-433efcfaf52b.png)

De esta manera se conectó a la nube. Continuando con la nube, se conectó por el otro extremo al cable modem de la casa IoT, a su vez este se conectó al Home Gataeway y este último a un PC. Despues de esto, los dispositivos inteligentes como el smartphone, la lampara, el ventilador, la puerta del garaje, ventana, puerta, laptop, cafetera y webcam fueron conectados automaticamente por Wi-Fi.

Para la red de oficina se utilizó uno de los routers conectados al proveedor para conectar nuevamente a otro router, este se conectó a un multilayer switch que su vez estaba conectado a un PC, un servidor, un WLC y un access point. El resto de dispositivos como smartphone, laptops y tablet se conetaron al acces point por medio de Wi-Fi.

**Subneteo LAN**

![image](https://user-images.githubusercontent.com/78554835/199610466-c89ca525-40ca-4ed6-9839-b2c4df055adf.png)

Por último la red requirio un servidor DNS al cual se le habilitó el servicio DNS con el nombre de la pagina "jmj.net" y la IP establecida. Para el servidor web se activó el servicio HTTP añadiendo el codigo HTML de la pagina. Estos servidores se conectaron a un switch y este al router proveedor.

# 2. Resultados

### Comunicación entre usuarios de la misma VLAN

![4558c0af-4e34-42eb-842f-3e65af3ad468](https://user-images.githubusercontent.com/78554835/199779797-20c6d4ad-659c-49b0-b49a-17599026d628.jpg)

### Comunicación entre usuarios de distintas VLAN

![83c1c995-0932-4b90-aca3-7125b3b3b43b](https://user-images.githubusercontent.com/78554835/199779890-9a826911-99fb-4e44-813b-fae2f4e64dd1.jpg)

### Verificación RIPv2

![862fe5c7-8069-4e2e-882f-afd48bc8d025](https://user-images.githubusercontent.com/78554835/199780051-627fedb0-9421-4aa2-a578-6d61bbb4ac40.jpg)

### Configuración DHCP 

![c9a137f0-dc55-47d1-a5dd-a08e7b6e93f8](https://user-images.githubusercontent.com/78554835/199780259-ec9f85e8-8afd-421c-8109-89198cc77a13.jpg)

### Creación de VLANs de "Oficinas"

![0800b065-13b1-49ab-b7ba-d90bb86800b8](https://user-images.githubusercontent.com/78554835/199780418-294176c6-3d58-4100-8609-7fd443cff2cf.jpg)

### Pagina por el servidor DNS

![7377f2f4-4999-4554-9425-71574cbad1f0](https://user-images.githubusercontent.com/78554835/199780759-4fbb3ca7-6274-469f-916e-2c922a62a63b.jpg)

### Resultado de html 

![d92b012b-3cc2-4845-8775-d3ca70fe2242](https://user-images.githubusercontent.com/78554835/199780890-ef9e0dd2-e68c-4992-962b-582bdff2df28.jpg)
![0c91bb75-073d-4465-a3fc-4ac8fb4c1ea3](https://user-images.githubusercontent.com/78554835/199780906-05578aa9-5bf3-40fe-99ed-7d30a4440a38.jpg)

### Interfaz grafica desde laptop

![03ce12c0-673d-49c4-9756-5f3658d49f30](https://user-images.githubusercontent.com/78554835/199781121-2175c0ab-d71a-4de8-ae1c-4e9f333c1cfb.jpg)

### Red IoT

![840de051-aa90-4a6c-9a5e-4504bf695ae1](https://user-images.githubusercontent.com/78554835/199781214-8a1f5e8a-e463-42d0-b652-9258673d6a24.jpg)

### Programación de socket-TCP

![6bdf5d79-618b-4a4f-8d4c-8e09f5359e59](https://user-images.githubusercontent.com/78554835/199781480-4a982cb8-d788-463a-b9ea-0fbe9607f1d7.jpg)

# 3. Analisis

## Flujo bidireccional de datos generado al acceder a la página alojada en el servidor Web 

En este problema se observó que el mensaje sale desde el PC y sigue el camino por los routers, se devuelve y se reenvía al router proveedor, sigue los seridores y es rechazado por falta de información de la IP. Este envía la información necesaria y ahí se devuelve la información solicitada al servidor.

<img width="960" alt="Captura de pantalla 2022-11-03 12 25 02" src="https://user-images.githubusercontent.com/78554835/199792160-75cf4a34-1758-4778-b002-e94191eafb96.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 25 08" src="https://user-images.githubusercontent.com/78554835/199792178-0632f0c7-695e-4c83-b3b8-cccb017d3288.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 25 21" src="https://user-images.githubusercontent.com/78554835/199792188-6b598a3b-3c72-4325-803e-08d0a4404a3a.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 25 30" src="https://user-images.githubusercontent.com/78554835/199792200-5aa356fc-ab41-4bf1-a2a9-8b047ad8c191.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 25 41" src="https://user-images.githubusercontent.com/78554835/199792205-bed63cdd-a237-4fe0-86d3-c9115f6d8ae2.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 25 45" src="https://user-images.githubusercontent.com/78554835/199792221-41ade881-6a3d-4031-8bf1-40b40f26dd2d.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 25 48" src="https://user-images.githubusercontent.com/78554835/199792242-e8361f9f-6619-42dc-8d7d-af8af36e912f.png">



## Flujo bidireccional de datos generado al acceder desde los nodos terminales a la interfaz gráfica de gestión de los dispositivos IoT

<img width="960" alt="Captura de pantalla 2022-11-03 12 40 29" src="https://user-images.githubusercontent.com/78554835/199796843-26701e50-4a0d-48b7-a651-0a9df2fa0ea3.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 40 41" src="https://user-images.githubusercontent.com/78554835/199796978-3662dfbd-3312-4bf8-a777-0eb04646dffb.png">
<img width="960" alt="Captura de pantalla 2022-11-03 12 41 08" src="https://user-images.githubusercontent.com/78554835/199797027-1d8d726c-fdad-4cfc-a0c6-a5255cbb248e.png">
![image](https://user-images.githubusercontent.com/78554835/199797109-3666f8c7-88f7-40f7-b39c-83a920d2da29.png)


## Flujo bidireccional de datos generado por los PCs de la red “Campus” al ejecutar el script cliente basado en socket TCP y al conectarse con el servidor socket-TCP corriendo en el Servidor Web

La laptop se comunica con el HG y este envía un mensaje TCP a todos los dispositivos que estan conectados, repite este procedimiento con un HTTP. Los dispositivos responden con un mensaje TCP y el HG repite el paso anterior para empezar a detectarlos.


Al correr los sockets el mensaje se dirige al servidor y verifica si esta funcioando en otros dispositivos, este imprime la palabra "true" y procede a enviar el siguiente mensaje.


<img width="960" alt="Captura de pantalla 2022-11-03 12 57 16" src="https://user-images.githubusercontent.com/78554835/199800058-8db6fe37-ddf1-4e53-982c-3cbb9f772e1b.png">

![image](https://user-images.githubusercontent.com/78554835/199807330-5aeef244-bdb3-4c2a-861c-c54671358a34.png)


# Conclusiones

Apesar de las adversidades, encontramos la solución para los distintos problemas y de esta forma, este proyecto fue realizado de manera exitosa luego de distintas dificultades en el cableado estructurado y el establecimiento del protocolo DHCP. Esta practica nos permitio practicar y elaborar a fondo los conceptos vistos durante el semestre suministrandonos habilidades necesarias para simulación de redes y sus componentes.

# Recomendaciones

La única dificultad presentada fue que debido a problemas de comunicación y comprensión, se omitio en primer lugar la sala de cableado establecida por el docente y se realizo desde cero, por lo que se tuvo que comenzar el proyecto de nuevo una vez que ya se había terminado.
De igual forma hubo distintos problemas tecnicas en la configuración de distintos routers como por el ejemplo la configuración RIP en ellos, su solución fue establecer la versión 2.

# Referencias

[1] Juan M. Aranda. Cisco Switch - Basic configuration. Slides
[2] Reyes, J. (2017, 16 marzo). CONFIGURACION DE RIP VERSION 2. Sistemas Informática & Electrónica. https://jossjack.wordpress.com/2017/03/16/configuracion-de-rip-version-2/

[3] Networking Essentials - Cisco

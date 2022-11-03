#  1. Metodología 

## Montaje:
Para la elaboración de este proyecto se siguió utilizando la topología anteriormente trabajada y desde ese punto se elaboró el resto del montaje. Para la primera sección designada como "campus" se utilizaron 12 PCs, 4 switches, un servidor y un router los cuales fueron posicionados siguiendo la imagen establecida en la guía, que en este caso es una topología en forma de árbol. En modo fisico se conectaron 4 PCs a cada switch (uno de ellos conectado al servidor), que a su vez se conectaron al switch sobrante y este se conectó al router, despues de esto se procedió a hacer el cableado estructurado. El siguiente paso fue realizar el procedimiento de subneteo de esta sección y crear las VLANs y activar el protocolo DHCP para que las IP fueran asignadas de forma dinámica. 

**Subneteo campus**

![image](https://user-images.githubusercontent.com/78554835/199609730-b3fc17bc-458e-4e69-919f-c0bbe9c63b7a.png)

![image](https://user-images.githubusercontent.com/78554835/199586103-f4bfa534-90a8-411c-8f0c-60cb67313e56.png)

Se realizó la configuración basica de los switches y routers, se asignarión las IPs y se verificó este procedimiento al igual que la existencia de las VLANs. 

**Subneteo WAN**

![image](https://user-images.githubusercontent.com/78554835/199642075-95bb5dd3-c319-4015-a9b8-433efcfaf52b.png)

**Subneteo LAN**

![image](https://user-images.githubusercontent.com/78554835/199610466-c89ca525-40ca-4ed6-9839-b2c4df055adf.png)

Para continuar se agregaron dos routers adicionales como parte central de la topología conectados por cable serial para lo que se tuvo que configurar el protocolo RIPv2, el cual se utiliza para intercambio de información de direcciones IP en tablas de enturamiento. Para esto añadimos los comandos necesarios en la consola de los tres routers. 

# 2. Resultados

## Configuración:
## Verificación de funcionamiento:

# 3. Analisis

## Flujo bidireccional de datos generado al acceder a la página alojada en el servidor Web 

## Flujo bidireccional de datos generado al acceder desde los nodos terminales a la interfaz gráfica de gestión de los dispositivos IoT

## Flujo bidireccional de datos generado por los PCs de la red “Campus” al ejecutar el script cliente basado en socket TCP 

## flujo bidireccional de datos generado por los PCs de la red “Campus” al conectarse con el servidor socket-TCP corriendo en el Servidor Web

# Conclusiones

# Recomendaciones

# Referencias

[1] Juan M. Aranda. Cisco Switch - Basic configuration. Slides
[2] Reyes, J. (2017, 16 marzo). CONFIGURACION DE RIP VERSION 2. Sistemas Informática & Electrónica. https://jossjack.wordpress.com/2017/03/16/configuracion-de-rip-version-2/

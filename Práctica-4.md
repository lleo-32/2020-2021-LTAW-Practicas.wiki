# Práctica 4: Chat Electron 


## Manual usuario

1. En primer lugar debes instalar los siguientes paquetes:

> npm i colors 

> npm i express 

> npm i socket.io 

> npm i websocket 

> npm i electron

> npm i ip

> npm i process

2. Después descarga los siguientes archivos

> chat-client.js

> chat.html

> chat.css  

> fondo.jpg

> index.html

> index.css

> index.js

> main.js

3. Ejecuta **npm start** en la terminal, dentro de la carpeta con los archivos

![](https://github.com/lleo-32/2020-2021-LTAW-Practicas/blob/main/P4/fotos%20wiki/wiki-p4.png)

4. Abre Firefox y copia **localhost:8080/chat.html**

![](https://github.com/lleo-32/2020-2021-LTAW-Practicas/blob/main/P4/fotos%20wiki/wiki2-p4.png)

5. ¡Listo para chatear!

## Documentación técnica 

-El servidor tiene una interfaz gráfica donde mostramos la siguiente información

* Version de Node
* Version de Electron
* Version de Chrome
* Arquitectura
* Plataforma
* Directorio
* Número de usuarios conectados
* Dirección IP
* Mensajes del chat
* Botón de pruebas para enviar un mensaje a todos los clientes conectados

En cuanto a los archivos, el servidor se encuentra en el **main.js**, la interfaz gráfica de la app en **index.js** e **index.html**. Los archivos **.css** dan estilo. En los ficheros **.json** se encuentran las dependencias del programa.

### Mejora

Se ha incluido más información sobre el sistema: arquitectura, plataforma y directorio. 
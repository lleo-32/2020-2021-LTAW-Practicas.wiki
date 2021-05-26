# Práctica 3: Mini-chat


## Manual usuario

1. En primer lugar debes instalar los siguientes paquetes:

> npm i colors 

> npm i express 

> npm i socket.io 

> npm i websocket 

2. Después descarga los siguientes archivos

> chat-server.js 

> chat-client.js

> chat.html

> chat.css  

> fondo.jpg

3. Ejecuta **node chat-server.js** en Ła terminal
4. Abre Firefox y copia **localhost:9000/chat.html**
![](https://github.com/lleo-32/2020-2021-LTAW-Practicas/blob/main/P3/imagenes%20wiki/wiki-p3.png)
5. ¡Listo para chatear!

## Documentación técnica 

-  Programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores.
- Cada vez que un usuario se conecta al servidor se le envia un mensaje de bienvenida, que sólo él ve, y se auncia al resto de participantes que se ha conectado alguien nuevo. 
- Se usa la biblioteca socket.io y el paquete express de Node.
- El servidor responde a comandos especiales:
> * /help: Mostrará una lista con todos los comandos soportados
> * /list: Devolverá el número de usuarios conectados
> * /hello: El servidor nos devolverá el saludo
> * /date: Nos devolverá la fecha
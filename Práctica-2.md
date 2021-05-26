# Práctica 2: Tienda online con interacción cliente - servidor


## Manual usuario

1. Descargar los archivos de la **carpeta tienda**
2. Lanzar el servidor con el comando **node tienda.js**
3. Abrir un navegador (Firefox) y copiar la URL **localhost:9000**
4. Para el login usaremos los usuarios **root** o **lleo**. 
5. En la barra de búsqueda puedes buscar los siguientes productos: carne, pollo, potato, cham, fresa o arándanos. Pulsando intro puedes ir a la página de cada producto y añadirlo al carrito.
6. Desde la página principal puedes acceder a la clasificación de los productos (tradicionales, veganos y dulces) y dentro de las mismas encontrarás los productos en concreto para poder añadirlos al carrito también. 
7. Para **procesar la compra** puedes usar los siguientes datos: **Dirección:** Calle de la calle, 10; **tarjeta:** 1234. 

![](https://github.com/lleo-32/2020-2021-LTAW-Practicas/blob/main/P2/tienda/imagenes%20wiki/wikip2.png)
![](https://github.com/lleo-32/2020-2021-LTAW-Practicas/blob/main/P2/tienda/imagenes%20wiki/wikip2.2.png)

## Documentación técnica 

### Front-end

En la página principal hay 3 imágenes donde cada una de ellas tiene asociada una página que incluye 2 productos. La tienda tiene **6 productos en total**, cada uno con su propia página. También tiene **login** y **barra de búsqueda**

### Usuarios

La tienda tiene **dos usurios**: root y lleo. Si se introduce otro se genera una página de login-ko

### Login

Para el login basta con introducir el nombre de usuario

### Procesamiento de la compra

Los productos seleccionados se procesan introduciendo dirección de envío y tarjeta. 

### Búsqueda con autocompletado 

Al escribir se sugieren los productos disponibles en la tienda. Basta con pulsar intro o darle a "buscar" para acceder a ellos. 



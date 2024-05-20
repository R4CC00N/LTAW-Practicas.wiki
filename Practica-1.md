# Practica 1
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P1/wiki/home_1.png)

## Introducción
En esta practica se pretendía desarrollar una tienda on-line, desarrollando un servidor para el back-end con el uso de Node.js y trabajar en el front-end para el uso del usuario usando Visual Estudio Code en donde trabajaremos con HTML, CSS y JavaScript.

En este caso se eligió una tienda de tecnología, con 3 categorías generales Monitores, Laptops y Periféricos y dentro de cada categorías existen 3 o 4 productos por categoría.

### Mejoras Front-End

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P1/wiki/Home.gif)

* Pagina principal.

   * animaciones realizadas en CSS para la pagina principal
       
       * Animaciones en hover de las cartas para la categoría.
       * Animaciones en hover de los botones.
       * Se añadió un fav.ico.

Las mejoras estéticas se mantendrán en la siguiente practica y es posible que no se mencionen como mejoras.

* Pagina de Error.

  * se creo una pagina para error 404 con animación en javascript 

* Pagina de productos.


![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P1/wiki/monitores.gif)



* Carrusel de los productos que se pueden mover con botones
* En el carrusel se puede observar el producto siguiente en una mini tarjeta con la misma función de carrusel.
* Las animaciones del carrusel es realizada por en el javascript.
* Además de añadirles un botón de compra que en este momento no funciona.
* También consta de un "header" simple en donde están los botones de Home, Contacto e info, en donde contacto e info se enlaza a la pagina de error para probar.


### Mejoras Back-End

   * se añadió la puerta de entrada trasera con la direccion "/ls".
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P1/wiki/lsDir.gif)
   * se uso un diccionario para el tipo de archivo que se solicita.

``` javascript
   //Tipos de archivo
  const tipo = {
    "html" : "text/html",
    "jpeg" : "image/jpeg",
    "jpg" : "image/jpg",
    "png" : "image/png",
    "PNG" : "image/PNG",
    "ico" : "image/ico",
    "css" : "text/css",
  };

```
## Manual de usuario.

1.- Instalación de Node.js
2.- Descargar archivos de P1 del repositorio 
3.- Abrir el terminal y localizar el lugar donde se ha descargado el archivo P1
4.- Ejecutar la tienda con el comando ``` node tienda.js ```
5.- Conectarse al servidor de la tienda con la IP del ordenador servidor y el puerto en la URL de la siguiente forma ``` http://localhost:9090```
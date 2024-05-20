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

2.- Descargar archivos de P1 de este repositorio 

3.- Abrir el terminal y localizar el lugar donde se ha descargado el archivo P1

4.- Ejecutar la tienda con el comando ``` node tienda.js ```

5.- Conectarse al servidor de la tienda con la IP del ordenador servidor y el puerto en la URL de la siguiente forma ``` http://localhost:9090```


## Documentación técnica.

### Front-end

La parte de front cuenta con la pagina principal llamada ```main.html```, esta pagina es la principal que será llamada como recurso raíz. Esta pagina principal llamara a los recursos como imágenes, hoja de estilos, códigos de JavaScript y demás.

Las paginas de las categorías en las que se dividen los productos son:

  * monitores.html
  * laptops.html
  * perofericos.html

En estas paginas se solicitara el archivo de ```carrusel.js``` encargado de las animaciones y funciones para las paginas de productos. Carrusel.js tomara los archivos que estén en las etiqueta anidadas carousel > list > item haciendo que todos los objetos dentro de esto efectúen el efecto carrusel.

### Back-end 

Para la creación del servidor con Node.js usaremos el puerto 9090, cuyo código estará situado en el archivo ```tienda.js``` el cual cuenta con funciones para el funcionamiento del servidor


Para la respuesta favorable usamos esta funcion
``` javascript
function ok200(res,data,tipo){

  res.writeHead(200, {'Content-Type': tipo});
  console.log("Peticion Recibida, 200 OK");
  res.write(data);
  res.end();

};
```

Para la creacion de la URL usaremos lo siguiente 


``` javascript
//Construir objeto url con la url de la solicitud
function info(req){
  
  let url = req.url==='/'?'/main.html':req.url;
  const resource = path.join(__dirname,url);
  
  return resource;
}
```


finalmete para la funcionalidad basica de la tienda tenemos el siguiente bloque de codigo 


``` javascript
 //Lectura sincrona
      fs.readFile(direccion, function(err,data) {
        //Fichero no encontrado
        if (err){
          //Lanza error
          console.log("Error!!")
          console.log(err.message);
          
          res.write(pag_404);
          res.end();
  
        }else{
  
          ok200(res,data,tipo);
        }     
      });
```


Como adicional tenemos una funcion para la lectura del directorio y el acceso a partir de la url "/ls"



``` javascript
// FUNCION PARA LS
function DirectoryLs(){
    // para LS
    const files = fs.readdirSync('./');
    ordFiles = '<p> DIRECTORIO </p>';
    for (var i=0; i<files.length;i++){
      ordFiles+='<p> * '+files[i]+'</p>'
    }
    return ordFiles
}
```


## Licencias

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

***
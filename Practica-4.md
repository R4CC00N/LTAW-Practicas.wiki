# Practica 4
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P4/wiki/server.png)

## Introducción

Para la practica usaremos Electron sobre el servidor de chat de la [Practica 3](https://github.com/R4CC00N/LTAW-Practicas/wiki/Practica-3) que deberá ser funcional en cualquier aplicación.

## Mejoras

* Mejoras precias de la P3.
* Parte visual realizada en CSS.
* Se visualiza información de conexión como la plataforma y la arquitectura del dispositivo en el que funciona el servidor.
* Se creo un icono para la aplicación.
* El servidor también puede mandar mensajes.

***
* En el empaquetado se genero un problema con las librearas a instalar y no se logro empaquetar.

## Manual de usuario 

1.- Instalación de Node.js

2.- Descargar archivos de P4 de este repositorio 

3.- Abrir el terminal y localizar el lugar donde se ha descargado el archivo P4

4.- Ejecutar el programa del chat con el comando ``` npm i ``` para la instalacion de los paquetes y para la ejecución del servidor  puede usar ``` nmp start ```. En el caso de tener el archivo empaquetado dar doble click en él.

5.- Conectarse al servidor del chat con la IP del ordenador servidor y el puerto en la URL de la siguiente forma ``` http://localhost:9090```

## Funcionamiento

El servidor tendrá la capacidad de ver el numero de usuarios conectados mas su nombre, la información de versiones de los data pack usados y una URL a la cual se pueden unir los usuarios para conectarse al chat. Como se puede apreciar también cuenta con el botón de envido de mensaje de prueba

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P4/wiki/server.gif)


## Documentación Técnica

El proyecto se divide en 2 carpetas y el ```main.js``` las carpetas son: 

* HUD: en la que se realizo la creación de la ventana emergente del servidor con su CSS y sus ficheros "js" para la funcionalidad de leer mensaje y enviarlo
* public: la carpeta que contiene todos los archivos de la practica P3 en donde se desarrolla la funcionalidad del cliente y sus distintos ficheros como el CSS y los javascript.


## Main.js

El código será el mismo que en la [Practica 3](https://github.com/R4CC00N/LTAW-Practicas/wiki/Practica-3) salvo que deberemos inserta código extra basado en la siguiente linea ``` win.webContents.send('A','B') ``` siendo A el tipo de acción que enviaremos  y B el mensaje a enviar.

* Por ejemplo en el "connect_login" anadiremos 
```  javascript
// para la ventana nueva
      win.webContents.send('Connected' ,clients)
      win.webContents.send('ChatGeneral' , ["general","server", "Se ha conectado: " + msg])
```
para que se refleje en la ventana del servidor.

* Para la creacion de la ventana usaremos lo siguiente:

Donde podremos variar el tamaño de la ventana y los accesos al sistema o preferencias.
``` javascript
win = new electron.BrowserWindow({
      width: 900,   //-- Anchura 
      height: 800,  //-- Altura

      webPreferences: {
        nodeIntegration: true,
        contextIsolation: false
      }
  });
```

***
## Licencias

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

***
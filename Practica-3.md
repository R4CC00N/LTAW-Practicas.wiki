# Practica 3
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P3/wiki/chat_p3.png)

## Introducción

La practica consistirá en realizar una aplicación de Chat Web en donde el servidor se encargara de procesar y enviar los mensajes que recibe.

## Mejoras

* Un panel de chat modificado y estéticamente limpio realizado con CSS
* Solicitud de ingreso al chat en el cual se puede agregar un nombre al usuario
* Comunicación General y Privada, esta ultima entre solo 2 clientes para que no se vea reflejado para todos.
* Un comando extra llamado ```/info``` para ver desde que sistema y arquitectura estas conectado.
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P3/wiki/extraInfo.gif)
* sonido en el mensaje

## Manual de usuario 

1.- Instalación de Node.js

2.- Descargar archivos de P3 de este repositorio 

3.- Abrir el terminal y localizar el lugar donde se ha descargado el archivo P3

4.- Ejecutar el programa del chat con el comando ``` npm i ``` para la instalacion de los paquetes y para la ejecución del servidor  puede usar ``` nmp start ``` o ``` node server.js ```

5.- Conectarse al servidor del chat con la IP del ordenador servidor y el puerto en la URL de la siguiente forma ``` http://localhost:9090```

## Demostración

* Inicio de usuario

Existen los nombres de usuarios ya restringidos por que están en uso, en ese caso no te permitirá iniciar sesión.
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P3/wiki/login.gif)

* Mensajes privados

Se podrán realizar entre los clientes en privado sin que se expongan en el chat general.
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P3/wiki/privado.png)

* Comandos

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P3/wiki/comandos.gif)

* Mensajes de los usuarios en el terminal

Se pueden ver las conexiones de los usuarios, el tipo de mensaje si es general o privado y el contenido del mensaje además de su dirección de origen.
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P3/wiki/mensajes.png)

## Documentación Técnica

El proyecto se ha basado en websockets, pero tambien tenemos una pagina de inicio del chat que se basa en HTTP y una vez que se realice la conexion al servidor con los sockets, estos se encargaran de el tratamiento de los mensajes.

Al analizar el programa nos centraremos en la seccion de conexion. El cual se divide en subsecciones tales como:

* connect_login 

cuando un usuario se a logueado correctamente en el chat. En donde se agrega a una chatList que se usara para ver cuantos usuarios y quienes están conectados. Además de darle un saludo cuando entra a la sala de chat general.

``` javascript
  // para login
socket.on("connect_login", (msg)=> {
    console.log('Nueva conexión: '.green)
    console.log(" Nombre del Usuario: " + msg.yellow + "  id: "+ socket.id.blue )
    
    // para conocer los nombres de los clientes y su ID
    clients.push({name: msg , id: socket.id})
  
    socket.broadcast.emit("message",JSON.stringify(["general","server", "Se ha conectado: " + msg]));
    
    // enviamos el evento chatlist que le llegara al usuario
    io.emit("chatList", JSON.stringify(clients));
    
    
    socket.emit("message", JSON.stringify(["general", "server" ,saludo + msg+ ", bienvenido!!" ]) );
  });
  
  console.log('** NUEVA CONEXIÓN **'.yellow);
```

* Disconnect

cuando ocurre una desconexión eliminamos del chatlist ese nombre y emitimos un mensaje en el chat de desconexion y ademas volvemos a enviar el numero de clientes y quienes estan conectados con el ```     io.emit("chatList", JSON.stringify(clients)); ```.

``` javascript
  //-- Evento de desconexión
  socket.on('disconnect', function(){
    console.log('CONEXIÓN TERMINADA CON: '.red  + socket.id.yellow);
    filtered_clients = []
    for (let i = 0; i <  clients.length; i++){
        if (clients[i].id == socket.id){
            io.emit("message", JSON.stringify([ "general", "server" ,"Se ha desconectado  " + clients[i].name ,"disconect" ,socket.id]));
        }else{
            filtered_clients.push(clients[i])
        }

    }
    clients = filtered_clients
    io.emit("chatList", JSON.stringify(clients));
});  
```
* Mensajes
En este caso dependera del tipo de mensaje que usemos, ya que si comienza con "/" se enlazara a la funcion ```specialCommand()``` si ese no es el caso dependera de si en el cliente enviamos un mensaje privado o uno general.

``` javascript
//-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
    //console.log("Mensaje Recibido!: " + msg.blue);
    MostrarConsola(msg , socket.id)

    let trozos = trocearMensaje(msg)
    console.log('trozos: ',trozos)
    //id,name,msgtext,msgCmd
    
        if (trozos[3] == "/"){
            //console.log('trozos: ',trozos)
            console.log('socket: ',socket)
          specialCommand(trozos[2], socket , trozos[1] , trozos[0])
          
        }else{
            if (trozos[0] == "general"){
                socket.broadcast.emit("message",JSON.stringify(msg));

            }else{

                destinatary = msg[0]
                msg[0] = socket.id
                io.to(destinatary).emit('message', JSON.stringify(msg));
            }
            
        }
  });
```

* specialCommand()

dependiendo del mensaje que tenga tras el "/" ejecutara un mensaje u otro.

``` javascript

//--- Funcion para comandos especiales ---//
function specialCommand(comand, socket , nameClient ,idClient){
    switch(comand){
  
      case "/help":
          socket.emit("message" ,JSON.stringify([idClient ,"server",ayuda]))
          break;
  
      case "/list":
          if (clients.length <=1){
              respuesta_ayuda = "Ningun Usuario Conectado, ademas de ti ➤" + nameClient
          }else{
              for (let i = 0; i <  clients.length; i++){
                  if (socket.id != clients[i].id){
                      respuesta_ayuda += "<br> ➤ " + clients[i].name
                  }
              }
          }
          socket.emit("message" ,JSON.stringify([idClient ,"server",respuesta_ayuda]))
          break;
  
      case "/hello":
          socket.emit("message" , JSON.stringify([idClient ,"server", saludo + nameClient ]))
          break;
  
      case "/date":
          socket.emit("message" , JSON.stringify([idClient ,"server", getDate()]))
          break;
      case "/info":
            socket.emit("message" , JSON.stringify([idClient ,"server", 'Usted esta en: '+process.platform+' con arquitectura: '+process.arch]))
           break;
      default:
          socket.emit("message" , JSON.stringify([idClient ,"server","Comando invalido, escribe /help para conocer todas las opciones"]))
          break;
  }
  
  }

```

* Para visualizar los mensajes de los usuarios usamos la funcion ```MostrarConsola()```


``` javascript
//-- Funcion para mostrar mensajes --//
function MostrarConsola(msg , id){
    console.log("**********************************".white)
    console.log("mensaje completo: ", msg)
    console.log("Mensaje recibido: ".magenta)
    console.log("origin id: ".red + id.yellow)
    console.log("origin name: ".red + msg[1].yellow)
    console.log("Destination id: ".green + msg[0].yellow)
    console.log("Destination name: ".green + msg[1].yellow)
    if (msg[0] == "general"){
        console.log("Message content: ".blue + msg[2].yellow)
    }else{
        console.log("Message content: ".blue + "CHAT PRIVADO".red)
    }
    console.log("**********************************".white)
  
  }
```
***
## Licencias

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

***

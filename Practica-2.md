# Practica 2
![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P2/wiki/main_login_logout.png)


## Introducción

Se mantienen las mismas mejoras que en la [Practica 1](https://github.com/R4CC00N/LTAW-Practicas/wiki/Practica-1) y se añaden extensiones sobre ella. Se pide que añadamos una base de datos, un sistema de inicio de sesión, un carrito de compra con su procesamiento de compra y una barra de búsqueda.

### Barra de búsqueda 

Funcionamiento de la barra de búsqueda y demostración de la pagina creada para el producto individual.

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P2/wiki/searchBar.gif)

### Login

* Usuarios permitidos para el login con contraseña y usuario

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P2/wiki/login.png)

* Pagina de login

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P2/wiki/usuarios.png)


### Procesar pedido

Pagina que se muestra cuando estas logueado en una cuenta y esta ha seleccionado algún producto.

![](https://github.com/R4CC00N/LTAW-Practicas/blob/main/P2/wiki/procesar_pedido.png)

### Mejoras 


  * Se mantienen las mejoras de la practica 1 en el aspecto del frente, ya que esta practica se centra en el back.

  * Se pedían mínimo tres productos y se ha extendido a 12 siendo 4 por categoría.

  * Se creo una pagina dedicada para el producto sugerido en la barra de búsqueda.

  * En la pagina que procesa el pedido se puede modificar la cantidad de objetos y se refleja en un cambio de precio.

  * En la pagina que procesa el pedido puede aparecer 3 casos.
      * no logueado
      * no items para comprar
      * con items para comprar

  * Botón de logout que elimina la cookie del usuario

  * El login por otro lado se verificara cuando se introduzca un usuario y su contraseña que estará reflejada en el JSON

  * El password tiene la opción de verse o mantenerse en incognito.

## Manual de usuario.

1.- Instalación de Node.js

2.- Descargar archivos de P2 de este repositorio 

3.- Abrir el terminal y localizar el lugar donde se ha descargado el archivo P2

4.- Ejecutar la tienda con el comando ``` node tienda.js ```

5.- Conectarse al servidor de la tienda con la IP del ordenador servidor y el puerto en la URL de la siguiente forma ``` http://localhost:9090```


## Documentación técnica.

### Front-end

La parte de front cuenta con la pagina principal llamada ```main.html```, esta pagina es la principal que será llamada como recurso raíz. Esta pagina principal llamara a los recursos como imágenes, hoja de estilos, códigos de JavaScript y demás.

Si bien el Front debía ser lo mas simple posible por que el peso recae en el Back para esta practica, se decidió agregarlo como una mejora a la practica.

Por ende la parte mas importante en esta practica será:

* ```main.html``` y sus derivados reflejados en la practica 1

* ```tienda.js``` que será el fichero en donde estará todo el código del back, es decir el servidor

* ```tienda.json``` en donde encontraremos la base de datos que se usara para el funcionamiento del servidor.

### Back-end 

La tienda en este caso a sufrido grandes cambios en relación a la anterior practica. Vamos a diferenciar los bloques mas importantes.

* Lectura de las peticiones

Pueden existir dos metodos para tratar las peticiones en nuestro caso usamos las dos GET para paramatros como el carrito, o la busqueda de productos y el POST para el Login por la privacidad que nos brinda.

Como podemos observar en el siguiente codigo usamos un metodo GET para el acceso a peticiones que se hacen por la URL

``` javascript
if(req.method=='GET'){
  if(recurso=='/ls'){
    //console.log('ENTRO EN LS')
    lsDir=DirectoryLs();
    ok200(res,lsDir,tipo);
  }
  else if(recurso=='/searchPage.html'){
    ok200searchPage(res,tipo,idProduct)
  }
  else if(recurso =='/product'){
    console.log("Peticion de Productos!")
    content_type = "application/json";
    console.log("  url: " +  direccion);

//-- Leer los parámetros
    let nameDir = req.url.split('?')[1];
    let nameOp = nameDir.split('=')[0]
    let nameProduct = nameDir.split('=')[1];

    if(nameOp == 'names'){
      nameProduct = nameProduct.toUpperCase();
     //console.log("  Nombre Producto: " +  nameProduct);
     let result = searchProducto(nameProduct)
     console.log('resultados: ',result);
     content = JSON.stringify(result);
      ok200(res,content,tipo);
    }
  }
  else if (recurso == '/ProcesoPedido.html'){
    console.log('Page cart')
    fs.readFile("ProcesoPedido.html", (err, data) => { if(!err){
      cookies = getCookies(req)
       manageCart(data,cookies ,function(error, data) {
        if (error) {
          console.log("Error!!")
          console.log(err.message);
          
          res.write(pag_404);
          res.end();
        } else {
          ok200(res,data,tipo) 
        }
      });
      }else{
        console.log("Error!!")
        console.log(err.message);
        
        res.write(pag_404);
        res.end();
      }
    });
  }else if (recurso == '/addCart'){
    let nameDir = req.url.split('?')[1];
    let product = nameDir.split('=')[1]
    console.log("IDPRODUCTO",product)
    cookies = getCookies(req)
    if (checkIDExists(product)){
      if(cookies['cart']  == null || cookies['cart']  == "" ){
        res.setHeader('Set-Cookie', "cart="+product+"_1" );
        ok200(res,"200 OK",tipo)
      }else{
        cart = cookies['cart'].split(":")
        cart = convert2Dic(cart,"_")
        if(cart[product] != null){
          cart[product] = String(Number(cart[product]) + 1) 
        }else{
          cart[product] = "1";
        }
        let cartCokie = ""
        Object.keys(cart).forEach(function(id) {
          cartCokie += id + "_" + cart[id] +":"
        });
        cartCokie = cartCokie.substring(0, cartCokie.length - 1);
        res.setHeader('Set-Cookie', ["cart="+cartCokie] );
        ok200(res,"200 OK",tipo)
      }

    }else{
      //Si pasa por aqui, es debido a que hay un error y el id que se busca NO existe
        //Lanza error
        console.log("Error!!")
        console.log(err.message);
    }

}
  else {
    // Lectura sincrona
    fs.readFile(direccion, function(err,data) {
      //Fichero no encontrado
      if (err){
        //Lanza error
        console.log("Error!!")
        console.log(err.message);
        
        res.write(pag_404);
        res.end();
      }

      else{
        // si es main me hace la deteccion del json PAGINA DINAMICA
        
        if(req.url === "/"|| req.url==="/main.html")
        {
          cookies = getCookies(req)
          ok200description(res,tipo,obj);
          //console.log('cookies: ',cookies)
          //console.log('OBJETOS: ',OBJETOS)
          
        }
        else{
          ok200(res,data,tipo);
        }

      }
    });
  }
}

```
A partir de aqui usaremos el metodo POST para procesar el usuario y la contraseña

``` javascript
else{
if (req.url == '/procesar') {
    
    // AQUI VA LA ACCION DE VER EL USUARIO Y LA CONTRASEÑA
    let body="";
    content_type = "text/html";
    content = RESPUESTA;
        //-- Si hay datos en el cuerpo, se imprimen
    req.on('data', (cuerpo) => {
      body += cuerpo.toString();
      //-- Los datos del cuerpo son caracteres
      req.setEncoding('utf8');
      console.log(`Cuerpo (${cuerpo.length} bytes)`)
      console.log(` ${cuerpo}`);
    });
    // Manejar el final de la solicitud
    req.on('end', () => {
        // Generar la respuesta
        const formData= new URLSearchParams(body);
        const username = formData.get('username')
        const password = formData.get('password')

        console.log("Nombre usuario:", username);
        console.log("Contraseña:", password);
        const userExists = usuarios.find(obj => obj.nombre_usuario === username && obj.password === password);
        
        if (userExists) {
          res.setHeader('Set-Cookie', `user=${username}`);
          res.writeHead(200, { 'Content-Type': 'text/html' });
          // PODEMOS CAMBIARLO POR UN HTML CREADO 

          res.write('<h1>Bienvenido ' + username + '</h1>');
          res.write('<a href="/">Pagina Principal</a>'); 
          res.end();
      } else {
        res.writeHead(404, { 'Content-Type': 'text/html' });
        res.write('<h1>Error 404: Usuario no encontrado</h1>');
        res.write('<a href="/login.html">Volver a intentarlo</a>'); // Agregar enlace de regreso
        res.end();
      }

    });

  }
  else {
    // Lectura sincrona
    fs.readFile(direccion, function(err,data) {
      //Fichero no encontrado
      if (err){
        //Lanza error
        console.log("Error!!")
        console.log(err.message);
        
        res.write(pag_404);
        res.end();
    
      }else{
        // si es main me hace la deteccion del json PAGINA DINAMICA
        
        if(req.url === "/"|| req.url==="/main.html")
        {
          cookies = getCookies(req)
          ok200description(res,tipo,obj);
          // console.log('cookies: ',cookies)
          // console.log('OBJETOS: ',OBJETOS)
        }
        else{
          ok200(res,data,tipo);
        }

      }
    });
  }
}
```
Dentro de todo este código se esta realizando un manejo de datos, dentro de todo el código gran parte se utiliza para procesar las peticiones que hacen al servidor.

Tambien contamos con funciones que son dedicadas al proceso de datos tales como:

* El reemplazo de texto en el HTML para hacer la pagina ```index.html``` dinámica:

``` javascript
function ok200description(res,tipo,obj){
  const Showsearch = ProductoDescripcion.replace('<!--SEARCH-CONTEINER-->', ShowSearch());
  const producto1=Showsearch.replace('<!-- PRODUCT1_PLACEHOLDER -->', ShowDescription().split(",")[0]);
  const producto2=producto1.replace('<!-- PRODUCT2_PLACEHOLDER -->', ShowDescription().split(",")[1]);
  const data=producto2.replace('<!-- PRODUCT3_PLACEHOLDER -->', ShowDescription().split(",")[2]);
  //data = manageMain(producto3, objetos ,cookies) 
  // cookie vacia
 //res.setHeader('Set-Cookie', 'user=');
 if (obj) {
  content = data.replace('<!--HOLA USUARIO-->', `<h3>Bienvenido: ${obj}</h3>`);
  
  console.log("Peticion Recibida, 200 OK");
  res.writeHead(200, {'Content-Type': tipo});
  res.write(content);
  res.end();
 }  
 else{
  res.writeHead(200, {'Content-Type': tipo});
  console.log("Peticion Recibida, 200 OK");
  res.write(data);
  res.end();
 }

};

```

* Funciones para mostrar los parametros que estaban en el JSON 

``` javascript
// funcion para crear mensaje que mostrara la informacion de JSON
function ShowDescription(){
  let htmlProductos = '';
  productos.forEach(producto => {
    htmlProductos += `
    <h1 class="producto">${producto.nombre}</h1>
    <p class="text"> ${producto.descripcion} </p>
    <a href="${producto.nombre.toLowerCase()}.html">
    <button class="btn"> Ver ofertas </button>
    </a>,`;
  });

  return htmlProductos;
}
```
* Funcion para la busqueda del producto 

Para el servidor realizamos una busqueda por el nombre del producto en esta función.
``` javascript
function searchProducto (nameProduct){
  let result = [];
  idProduct=[];
// id para objeto buscado
  for (let prod of OBJETOS) {
      //console.log('nombres: ',prod.name)
      //-- Pasar a mayúsculas
      prodU = prod.name.toUpperCase();
      console.log('nombres: ',prodU)
      //-- Si el producto comienza por lo indicado en el parametro
      //-- meter este producto en el array de resultados
      if (prodU.startsWith(nameProduct)) {
          result.push([prod.name,prod.category]);
          idProduct=prod.id
      }
      console.log('id:',idProduct)
  }
  return result;
}
```
Dicho nombre será obtenido por una petición Ajax producida en el cliente.

``` javascript
document.addEventListener("DOMContentLoaded", function(event) { 
    const searchBar = document.getElementsByClassName('searchBar')[0];
    const searchElements = document.getElementById('searchElements');
    searchBar.addEventListener('input', searchPreview);
    
    let searchResults = [];
    
    function searchPreview() {
        const search = searchBar.value;
        if (search.length >= 3) {
            const xhr = new XMLHttpRequest();
            xhr.open("GET", "/product?names=" + search, true);
            xhr.onreadystatechange = () => {
                if (xhr.readyState === 4 && xhr.status === 200) {
                    const results = JSON.parse(xhr.responseText);
                    searchElements.innerHTML = "";
                    for (let i = 0; i < results.length; i++) {
                        //searchElements.innerHTML += `<button class='elementSearched' onclick="location.href=' ${results[i][1]}.html'"> ${results[i]} </button>`;
                        searchElements.innerHTML += `<button class='elementSearched' onclick="location.href=' searchPage.html'"> ${results[i]} </button>`;
                    }
                    searchResults = results;
                }
            };
            xhr.send(); // Envío de la petición
        } else {
            searchElements.innerHTML = "";
        }
    }
});
```


## Licencias

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

***
# Práctica 3:Websockets
![Encabezado](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/portada_P3.JPG?raw=true)

# Índice
* [Introducción ](##Introducción)
* [Documentación técnica](##Documentación)
  * [Front-end](###Front-end)
  * [Back-end](###Servidor)
* [Manual de usuario](##Manual)
* [Mejoras](c)

## Introducción

En esta practica el objetivo es programar una aplicación Web de chat, utilizando websockets a traves de la biblioteca Socket.io

## Documentación técnica:  
La practica 3 se encuentra almacena en el [repositorio 3](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/tree/main/P3), en este repositorio veremos 3 carpetas y un archivos, nos quedaremos solo con la carpeta "public" y el archivo server.js.  
### Front-end
Dentro de la carpeta public se encuentra la parte que se centra sobre todo en el Front-end(hoja de estilo, html, js del cliente y el sonido que tiene el chat al recibir cualquier notificación), tiene un diseño simple, pero practico, (La estética de esta pagina se irá mejorando).  
* Client.js:  
Se encarga del correcto funcionamiento del cliente con el navegador y intercambia información con el servidor.
1. Lo primero que hace es coger algunos elementos de html, los cuales irá modificando.
2. Creo un websockets, es decir , establezco la conexión con el servidor.
3. Enviamos mensajes en el display con innerHTML(), tambien al recibir mensajes escucharemos una notificación.
4. Al apretar el botón enviamos el mensaje al servidor con socket.send(mensaje)  
5. En el ultimo apartado obtenemos el nombre que el usuario decide ponerse, en el caso de que no se identifique su nombre por defecto será desconocido.
 
### Back-end
La parte del servidor, back-end, esta formada principalmente por server.js.
Primero vamos a hablar un poco sobre la parte del server y explicar su función.  

Para la realización de esta practica hemos utilizado como plantilla el ejemplo 9 dado en la sesión 9 de clase y modificado de tal forma que logremos tener un chat que cumpla una serie de requisitos.
1. Primero hemos importado los módulos que vamos a utilizar( _socket.io, http, express y colors_) y indicado en el que va a escuchar el server(9000 pero se podría cambiar).  
2. Con express creamos una aplicación web ´´´const app = express();´´´  
3. Creamos un servidor asociado a la app de express creada en al paso anterior.  
4. creamos el servidor de websockets, asociado al servidor htttp.
5. Definimos el punto de entrada de la aplicación web, el punto de entrada será chat.html.  
``` javascript
//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Definir el punto de entrada principal de mi aplicación web
app.get('/', (req, res) => {
  path = __dirname +"/public/chat.html";
  res.sendFile(path);
});

//-- Esto es necesario para que el servidor le envíe al cliente la
//-- biblioteca socket.io para el cliente
app.use('/', express.static(__dirname +'/'));

//-- El directorio publico contiene ficheros estáticos
app.use(express.static('public'));
```  
6. Ahora pasamos con la gestión de sockets io, para explicar esta parte primero adjunto codigo y posteriormente lo comento.  
``` javascript
//------------------- GESTION SOCKETS IO
//-- Evento: Nueva conexion recibida
io.on('connect', (socket) => {
  contador += 1;
  socket.send("Bienvenido a este magnifico chat");
  console.log('** NUEVA CONEXIÓN **'.yellow);
  io.send("Se ha metido un nuevo usuario");
  //-- Evento de desconexión
  socket.on('disconnect', function(){
    contador -= 1;
    console.log('** CONEXIÓN TERMINADA **'.yellow);
  });  

  //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg,)=> {
    const myset = new Set();
    const mensajedividido = msg.split(" ");
    const nick = msg.split(":")[0];
    const contenido = mensajedividido[1];
    
    if (todo.includes(nick)){
      console.log("aqui",todo)
    }else{
      todo += "&nbsp&nbsp&nbsp" + nick + "<br>"
    }


    console.log("Mensaje Recibido!: " + msg.blue);
    if(contenido.charAt(0)=="/"){
      if(contenido == "/help"){
        socket.send("Comandos soportados:<br>" + "<u><n>/help:Comando utilizado<n/></u><br>" +
                    "<u><n>/list:Numero de usuarios conectados<n/></u><br>" + "<u><n>/hello:EL server te saluda<n/></u><br>" +
                    "<u><n>/date:Fecha y hora<n/></u><br>" + "<u><n>/usuario:Usuarios que han participado en la sesión<n/></u><br>")
        console.log("estamos en help", msg);
      }else if(contenido == "/list"){
        console.log("estamos en list",  todo);
        socket.send("Numero de usuarios conectados: " + contador);
      }else if(contenido == "/hello"){
        console.log("estamos en hello", msg);
        socket.send("Hola");
      }else if(contenido == "/date"){
        socket.send(Date());
        console.log("/date", Date());
      }else if(contenido == "/usuarios"){
        console.log("/date", Date());
        socket.send("Usuarios que han participado en esta sesión:" + todo);

      }else{
        socket.send(msg);
      }
    }else{
      io.send(msg);
    }

    //-- Reenviarlo a todos los clientes conectados
    
  });
});
```  
Este es el evento: nueva conexión encendidad, cada vez que se conecta un cliente estaremos aqui, al igual que para el envio de mensajes entre clientes o las solicitudes de comandos (/help, /list, /hello, /data), aquí incrementa nuestra variable contador (definida en el inicio del programa) la cual lleva la cuenta de los usuarios conectados(en el caso de desconexión mas también varia).  
Lo mas importante es el funcionamiento de ```io.send() ```  que reenvía a todos los clientes conectados y  ```socket.send()``` solo envía el mensaje al cliente que realizo la acción (con esto realizamos alguna de las especificaciones de la practica).  
Dentro de de este evento tenemos otro evento que se encargar de reenviar a todos los clientes el mensaje recibido, en este apartado he querido añadir un "if" para retener en un array  la información de los participantes de la sesión del chat, también, en este apartado detecta si el cliente ha querido enviar un mensaje o un comando y se encarga de generar una respuesta dependiendo de la solicitud.  

7. Por ultimo lanzamos el servidor.  

## Manual de usuario  

1. Para el correcto funcionamiento del chat es necesario instalar los paquetes externos websocket, express, colors y socket.io. Utilizaremos NPM, que es un gestor de paquetes en línea de comandos, utilizando los siguientes comandos podremos descargarnos los 4 paquetes:
    * npm i websocket
    * npm i socket.io
    * npm i express
    * npm i colors
2. Una vez hemos hecho el paso 1 nos dirigimos con la terminal al lugar donde tenemos los archivos del chat y ejecutamos la siguiente linea de comandos.
    * node server.js
3. Ya tenemos el servidor iniciado , si nos fijamos, la linea de comandos nos facilita el enlace para acceder al chat

![imagen terminal](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/captura-terminal.JPG?raw=true)

4. Podemos abrir las paginas que queramos y probar el funcionamiento del chat.

Adjunto unas capturas en las que se enseña gran parte del funcionamiento del chat:
![Captura1](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/captura1-p3.JPG?raw=true)
  
En el caso de que se vea demasiado pequeño te dejo por aquí el enlace donde se encuentra la imagen [enlace](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/captura1-p3.JPG?raw=true)
Hemos abierto 4 chats, vemos como cada chat da la bienvenida al ususario de forma individual y advierte de la incorporación de un nuevo miembro. La siguiente captura será con cada chat con un comando "/" y con un nombre de usuario  (el que indique el cliente).  
![captura2](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/Captura2-p3.JPG?raw=true)  
Destacar que no se ve la barra donde el cliente escribe porque se encuentra mas abajo, debido al tamaño de cada página. Al igual que en la anterior captura dejo en enlace  [enlace](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/Captura2-p3.JPG?raw=true)  
En esta segunda captura se ha realizado una breve conversación y cada usuario ha ejecutado un comando(enrique-/ususarios, fulanito-/date, pepe/help y Menganito-/list), también se ve como se identifica en todo momento al locutor.


## Mejoras

A demás de cumplir todas las especificaciones he incluido las siguientes mejoras.
* Incorporación de un ruido que notifica la llegada del mensaje.
* Identificador del usuario
* Nuevo comando /usuarios que nos registra a todos los participantes que han hablado en el chat  

## Autores  
* [Enrique Estebaranz Redondo](https://github.com/EnriqueEstebaranz)

## Licencia  
![Imagen](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)
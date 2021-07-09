# Práctica 1:Node.js
![Encabezado](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/PortadaP1.JPG?raw=true)

# Índice
*  [Introducción ](##Introducción)
* [Documentación técnica](##Documentación)
  * [Front-end](###Front-end)
  * [Servidor Web](###Servidor)
* [Manual de usuario](##Manual)
* [Mejoras](##Mejoras)

## Introducción

Esta es nuestra primera práctica de la asignatura de **Laboratorios de Tecnologías Audiovisuales en la web**. El objetivo de está practica es hacer una página web  de una tienda básica, la cual tiene que estar compuesta por dos partes, **servidor web** y **front-end**.  
* El servidor web se implementa con la utilización de node.js, utilizando módulos http y fs.  
* La parte Front-end se realizará con páginas estaticas, HTML y css.  

La finalidad de esta practica es familiarizarnos con Node.js , debido a que la utilización de html y css ya fue visto el año pasado en la asignatura de CSAI.

## Documentación técnica:
La práctica 1 se encuentra almacenada dentro de mi repositorio de 2020-2021-LTAW-Practicas, en la carpeta practica 1, dejo un enlace por aquí.
[Repositorio-P1](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/tree/main/P1)  
Este es mi repositorio: ![Repo](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/repositorioP1.JPG?raw=true)  
Nos lo podemos descargar y una vez lo tenemos descargado podemos prescindir de las 4 primeras carpetas (Imagenes-Wiki, S02, S03 y imágenes). En la carpeta imágenes se encuentran todas las imágenes o gifs necesarios para la practica 1, pero las páginas de la tienda accede a estas imagenes con el enlace correspondiente de github. El resto de archivos (HTML, css y js) son todos necesarios para el correcto funcionamiento de la tienda.

### Front-end

Front-end se encarga del diseño de nuestro software. Este diseño esta formado por varios documentos html, varias hojas de estilo css y un archivo js el cual lo implemente para hacer pruebas con la tienda(la única función que tiene es inventarse el stock de cada producto).  
El diseño se podría dividir en 3 partes
* homepage: es la pagina principal, desde esta pagina podemos acceder a cualquier página de nuestros 6 productos(naves), dispone de su hoja de estilos propio (estilos.css).
* Productpage: tenemos 6 productos, luego también tenemos 6 archivos html por cada producto, estas páginas disponen tambien de su propia hoja de estil (estiloProductpage.css) aunque también utilica la hoja de estilos de nuestra homepage(estilo.css).
* Errror: en esta parte se encuentran las paginas de error que tiene nuestra tienda, he puesto 2, una que es el error 404 que sale cuando sucede cualquier error, por ejemplo a l ahora de escribir la dirección y el otro error que he puesto es el 501, este error indica que algo no está implementado y he hecho que salte cuando intentamos acceder a alguna opción de nuestra tienda la cual aún no hemos desarrollado.

### Servidor Web

También conocida como back-end esta formado un único archivo, tienda.js, corresponde con el archivo webserver.js de la foto del repositorio el cual ya he cambiado de nombre y este js se encarga de procesar la entrada desde front-end.

1. Lo primero que se hace es requerir los modulkos necesarios, en este caso http,fs y url, tambien he declarado una variable para el módulo path y poder sacar de una forma más fácil las extensión.
Posteriormente definimos nuestro puerto (el puerto es 9000 porque es una de las especificaciones del enunciado).  
```javascript
//--  Accedemos a todos los elementos del módulo http.
const http = require('http');
//-- utilizamos el módulo fs
const fs = require('fs');
//-- Utilizamos el modulo url
const url = require('url');
//-- Importamos el modulo path con el objetivo de usar la funcion 
var path = require('path');
//-- El servidor debe escuchar en el puerto 9000(especificación de 
//-- la practica).
const PUERTO = 9000;
```  
2. con ```const server = http.createServer(function(req, res)``` se crea el servidor con una función de retrollamada.  
Luego analizamos el recurso y construimos el objeto url, con la url de la solicitud, si url.pathname = "/" hacemos que le devuelva homepage para que pueda comenzar la experiencia del usuario, sino le llevara al archivo solicitado o en el caso de que no exista a errorpage, para manejar esto declaramos file , la cual irá cambiando segun nuestra navegación.  
3. Otro punto importante del back end es la obtención de la extensión para almacenarla y que content-tipe funcione de forma correcta con los distintos archivos:  

```javascript
    const contentTypesExtensions = {
        ".html":       "text/html",
        ""     :       "text/html",//-- asigno el valor "" para areglar el error cuando el
                                   //-- usuario busca algo sin extensión que no existe la
                                   //-- pagina tiene que ser la de error que estará en html
        ".css" :        "text/css",
        ".js"  : "text/javascript",
        ".ico" :     "image/x-icon"
    };
    var extension = path.extname(file);
    var contentType = "";
    console.log("Extensión:", extension);

    //-- Este if nos permite que el servidor no pete cuando el usuario escribe mal la extensión.
    if (extension in  contentTypesExtensions){
        contentType = contentTypesExtensions[path.extname(file)]
    }else{
        console.log("La extension-> "+ extension + "  NO es valida");
        contentType = contentTypesExtensions[path.extname("errornotfound.html")];
    }
    console.log("contentType",contentType)
    console.log("filee",file)
```  

Básicamente lo que hago es extraer la extensión del archivo mediante path.extname(file) y dependiendo de la extensión con nuestra constante contentTypesExtensions lo pasamos y le atribuimos su content-type, luego hemos hecho un if para intentar manejar los posibles errores que pueden suceder al intentar navegar el usuario por la tienda. 
   
4. Con el modulo fs, usando readFile y una fucnión de retrollamada controlamos varías cosas: Controlamos si la pagina pedida es ls (mejora recomendada de la práctica) controlamos si el ususario ha querido acceder mediante algún botón de la tienda a una función aun no implementada o tambien podemos controlar si intenta acceder a una página que no se encuentra en los archivos, dependiendo de lo que suceda enviaremos el codigo de error o confirmación con su mensaje correspondiente. 

```javascript  
 fs.readFile(file, function(err, data) {
        if (file == "ls") { 
            var numFile ="";
            fs.readdir("./", function(err, carpeta) {
                var contenido ="Listado de todos los archivos" + "\n" + "<br>" + "\n";
                
                res.statusCode = code;
                res.statusMessage = code_msg;
                res.setHeader('Content-Type', contentType);
                if (err){
                    console.log("Error!!" + err.message);
                }
                numFile = carpeta.length
                for(i = 0; i< numFile; i++){
                    contenido = contenido += ("&nbsp&nbsp&nbsp&nbsp Archivo"+ (i+1) + 
                                              ": " + carpeta[i] + "\n" + "<br>" + "\n");
                }
                res.write(contenido)
                fs.writeFileSync("ls.html", contenido);
                //-- Creamos un archivo html llamado "ls,html" que contiene el listado.
                console.log("Estamos aquí")
                res.end()

            });
        }else if (err){
            code = 404;
            code_msg = "Not Found";
            data =fs.readFileSync("errornotfound.html");
            console.log("Error!!" + err.message);
            res.statusCode = code;
            res.statusMessage = code_msg;

            res.setHeader('Content-Type', contentType);
            //-- vale igual-res.writeHead(404,{'Content-Type': contentType})
            res.write(data);
            res.end();
        } else if (file == "errorpage.html"){
            //-- errorpage.html esta asignado para que salte al dar algo no implementado.
            //-- De esta forma diferencio algunos errores.
            code = 501; //-- Codigo de error que indica que no está implementado.
            code_msg = "Not Implemented";
            console.log("Esto no esta implementado aun")
            res.statusCode = code;
            res.statusMessage = code_msg;
            res.setHeader('Content-Type', contentType);
            //-- vale igual-res.writeHead(501,{'Content-Type': contentType})
            res.write(data);
            res.end();
        }else {
            console.log("Lectura completada...\n")
            console.log("Contenido del fichero:")
            console.log("Archivo",file,"")
            //-- console.log(data.toString());
            res.statusCode = code;
            res.statusMessage = code_msg;
            res.setHeader('Content-Type', contentType);
            //-- vale igual-res.writeHead(200,{'Content-Type': contentType})
            res.write(data);
            res.end();
        }
    });
```

5. También en el código que se ha dado arriba nos devuelve los recursoso solicitados y podemos ver la funcionalidad de content-type y con res.write escribiendo.

6. Para ir finalizando activamos el servidor para que escuche en el puerto, en este caso el puerto es 9000 y mediante la consola le facilito al usuario el acceso a la pagina web mediante un link.
```javascript
console.log("Lectura asíncrona de un fichero");
server.listen(PUERTO);
console.log("Static file server running at\n  => http://localhost:" 
            + PUERTO + "/\nCTRL + C to shutdown");
```


## Manual de usuario  
No sabia sobre que realizar la tienda y inspirado por una colección se me ocurrió la idea de hacer una tienda de naves, con temática Star Wars. Se recomienda que se haga en firefox  
1. Lo primero de todos es abrir una terminal y acceder al lugar donde tenemos los archivos de la tienda (mediante la utilización del comando "cd" nos podemos mover por la terminal),despues ejecutamos el comando.
    * node tienda.js  
y en la terminal se nos facilitara el enlace (http://localhost:9000/)  
![captura terminal](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/terminal-p1.JPG?raw=true)  
2. Ya podemos ver nuestra tienda:  
![Tienda](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/tienda-homepage.JPG?raw=true)  
El botón de la izquierda del todo abre una especie de pestaña en el que aparecen las naves y puede seleccionarlas, luego tenemos el botón buscar, este botón no funciona, si el usuario le da saltara un error 501 indicando que no esta implementado, luego tenemos el botón home(nos lleva a la pagina principal) y refresh, refresca la pagina, en este caso nos dará igual el botón home porque ya estamos en ella.  
Abajo de la barra que acabamos de comentar se encuentran las 6 naves que están a la venta, podemos clicar en ellas y nos llevará a una pagina del producto, también destacar la incorporación de texto frotante con una pequeña información de la nave que salta cuando pasamos el raton por encima del apartado información.  
3. Esta es una de las 6 páginas de productos que tenemos, en este caso la captura es del producto 1.  
![Captura productpage](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/productpage-p1.JPG?raw=true)  
El funcionamiento de la página es el mismo que el de homepage, en este caso también he incorporado dos botones, uno de Añadir a la cesta, y otro de comprar ya, los cuales intentan imitar a la estructura de la tienda de amazon, al no estar implementado nos saltará esta pagina.  
![error captura](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/error-p1.JPG?raw=true)  
En el caso de que se busque algún archivo que no existe, saltará esta captura de error.  
![error notf](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/404error-p1.JPG?raw=true)  
4. Por ultimo también he realizado la mejora recomendada de /ls  
![ls](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/ls1-p1.JPG?raw=true)
Gracias a esta linea->fs.writeFileSync("ls.html", contenido);<- genero un archivo html que almacena la información de ls, he decidido dejarlo porque es una forma de demostrar que ls es una página dinámica, si una vez he hecho el primer ls como hemos visto en la captura anterior, refresco, entonces tendrá que detectarme el archivo que ha creado anteriormente y serán 1 archivo mas, adjunto captura.  
![ls-2](https://github.com/EnriqueEstebaranz/2020-2021-LTAW-Practicas/blob/main/P1/Imagenes-Wiki/ls2-p1.JPG?raw=true)  
Como hemos dicho antes, efectivamente, ahora aparecen 20 archivos, ls.html es el archivo9.

## Mejoras  
Además de realizar todas las especificaciones de la práctica  he implementado alguna mejora.  
* /ls mejora recomendada.
* Multitud de funciones útiles para la tienda en la parte front-end y sus hojas de estilo.

## Autor  
* [Enrique Estebaranz Redondo](https://github.com/EnriqueEstebaranz)

## Licencia  
![Imagen](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

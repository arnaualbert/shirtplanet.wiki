<p><img src="https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/Portada.JPG"600">
</p>

***

## Indice
# - [Introducción de el trabajo](#Introducción-de-el-trabajo).
# - [Diseño](#diseño).
## - [Web Principal](#Web-Principal).
## - [Web productos](#Web-Productos).
# - [Pagina Principal](#pagina-principal).
## - [Header](#Header).
## - [Barra de navegación](#Barra-de-navegación).
## - [Mapa](#mapa).
## - [Footer](#footer).
## - [Página de productos principal](#Página-de-productos-principal).
## - [Página de productos](#Página-de-productos).
## - [Sección de compra](#Sección-de-compra).
# - [Conclusión](#Conclusión).
## - [Conclusión técnica](#Conclusión-técnica).
## - [Conclusión personal](#Conclusión-personal).
### - [Conclusión personal Arnau](#Conclusión-personal-Arnau).
### - [Conclusión personal Iker](#Conclusión-personal-Iker).
### - [Conclusión personal Julio](#Conclusión-personal-Julio).
# - [Webgrafía](#Webgrafía).

***
# Introducción de el trabajo

Nuestro proyecto se basa en la creación de una pagina web para una tienda de camisetas, en la web nos han pedido que dispongamos de sus productos con su precio y descripción, su anuncio, su ubicación , que utilizamos los colores de su marca , la creación de un logotipo, y que no utilizemos la fuente Broadway.
***
# Diseño
## Web Principal. 
![diseño1](https://user-images.githubusercontent.com/75489909/118664410-bc5aca00-b7f1-11eb-8df9-d5ff1527450f.JPG)
## Web productos.
![diseño2](https://user-images.githubusercontent.com/75489909/118664426-c086e780-b7f1-11eb-9fea-63a7e2b44dcd.JPG)

***

# Pagina Principal

## Header
```CSS
.headerl {
    width: 50%;
    float: left;
    background-color: #B15AA1;
    color: black;
    text-align: right;
}

.header2 {
    width: 50%;
    float: left;
    background-color: #B15AA1;
}

.headerr {
    width: 50%;
    float: right;
    background-color: #000000;
    color: #B15AA1;
}

```
```HTML
<div id="header">
        <div class="headerl">
            <h1 class="header2"><img src="img/logo/logo3.png"></h1>
            <h1 class="headerl">Shirt</h1>
            <h3 class="headerl">Tu tienda de camis</h3>
        </div>
        <div class="headerr">
            <h1 class="headerr"><img src="img/logo/logo3.png"></h1>
            <h1 class="headerr">planet</h1>
            <h3 class="headerr">etas de confianza</h3>
        </div>
</div>
```
## Resultado 
![headerResultado](https://user-images.githubusercontent.com/75489909/118665331-82d68e80-b7f2-11eb-8119-7dd8cebeda40.jpg)
### - [Ir al Índice](#Indice).

***

# Barra de navegación
Para la barra de navegación decidimos usar una barra de navegación de la pagina https://www.w3schools.com/css/css_navbar_horizontal.asp llamado : Sticky Navbar , lo que hicimos nosotros fue modificarlo dando-le los colores de la empresa de camisetas que nos dijeron para así tenerlo adecuado a la web , también le añadimos una “función” para que el desplazamiento sea “suave” es decir que sea mas lento eso lo hicimos con el HTML{scroll-behabvior: smooth;}, también le añadimos los iconos de Font Aweasome de la flecha hacia arriba , el hombre y la mujer para indicar los géneros y en las paginas secundarias también añadimos el icono de la casa para que se dirija ha la página principal.
```CSS
html {
    scroll-behavior: smooth;
}

.navbar {
    overflow: hidden;
    background-color: violet;
    position: sticky;
    top: 0;
    width: 100%;
}

.navbar a {
    float: left;
    display: block;
    color: #f2f2f2;
    text-align: center;
    padding: 14px 16px;
    text-decoration: none;
    font-size: 17px;
}

.navbar a:hover {
    background: #ddd;
    color: black;
}

.main {
    padding: 16px;
    margin-top: 30px;
    height: 1500px;
}
```
```HTML
<div class="navbar">
        <a href="#header"><i class="fas fa-arrow-up"></i></a>
        <a href="#section1"><i class="fas fa-male"></i></a>
        <a href="#section2"><i class="fas fa-female"></i></a>
        <a href="./Frikie/index.html">Friki</a>
        <a href="./Formal/index.html">Formal</a>
        <a href="./Informal/index.html">Informal</a>
</div>
```
## Resultado:
![Barra de navegación](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/MenuResultado.jpg)
### - [Ir al índice](#Indice).

***

# Mapa
En el mapa estamos indicando la ubicación de la tienda física de ShirtPlanet para ello fuimos a Google Maps al apartado de compartir ubicación, después dimos insertar código y lo insertamos en nuestra web , para el tamaño creamos la etiqueta iframe y le dimos las propiedades para que quede alargado y bajo.
```CSS
iframe {
    width: 100%;
    height: 19vw;
}
```

```HTML
<div class="column row">
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d11993.41333537582!2d1.977151163097559!3d41.27941397154554!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x12a482b9933743e9%3A0x4d72b99ce06e2a20!2sCarrer%20de%20l&#39;Onze%20de%20Setembre%2C%2015%2C%2008860%20Castelldefels%2C%20Barcelona!5e0!3m2!1sca!2ses!4v1620921963684!5m2!1sca!2ses"
             style="border:0;" allowfullscreen="" loading="lazy"></iframe>
</div>
```
## Resultado:
![Mapa](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/MapaResultado.jpg)
### - [Ir al índice](#Indice).


***

# Footer
Con el footer lo que hemos querido hacer es facilitar las redes sociales de la tienda online: Instagram, Twitter, WhatsApp y correo electrónico para atender a las preguntas o peticiones de los clientes. La estructura que hemos utilizado es de una fila para el título y dos columnas en las que poner las redes sociales junto a sus iconos, cada red social tiene una.
```CSS
#footer {
    background-color: #B15AA1;
    color: blanchedalmond;
    height: 25%;
}
```
```HTML
<div id="footer" class="row ">
      <div class="column1">
          <h1>Gracias por pasaros por nuestra página</h1>
      </div>
      <div class="column2">
          <a href="https://twitter.com/ShirtplanetSmx2" target="_blank">
              <p>Nuestro Twitter <i class="fab fa-twitter"></i></p>
          </a>
          <a href="https://www.instagram.com/shirt_planet_smx2/" target="_blank">
              <p>Nuestro Instagram <i class="fab fa-instagram"></i></p>
          </a>
      </div>
      <div class="column2">
          <a href="mailto:shirtplanetsmx2@gmail.com" target="_blank">
              <p>Envíanos un correo <i class="far fa-envelope-open"></i></p>
          </a>
          <a href="https://wa.me/663209421?text=Me%20interesa%20el%20producto%20que%20esta%20en%20venta" target="_blank">
              <p>whatsapp <i class="fab fa-whatsapp"></i></p>
          </a>
      </div>
</div>
```
## Resultado:
![Footer](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/FooterResultado.jpg)
### - [Ir al índice](#Indice).

***

# Página de productos principal

```CSS
.row:after {
    content: "";
    display: table;
    clear: both;
}

.column {
    flex: 50%;
    padding: 5%;
}

.nombre {
    width: 16.6%;
    float: left;
    text-align: center;
    color: azure;
    padding: 5px 5px 10px 5px;
}

#section1 {
    background-color: black;
}
```
```HTML
<div id="section1" class="row">
      <div class="column">
          <div class="nombre">
              <a href="./Formal/pc/m1.html"><img src="./img/formal/m1.jpg"></a>
              <p>Camisa Carvaggio</p>
          </div>
          <div class="nombre">
              <a href="./Formal/pc/m2.html"><img src="./img/formal/m2.jpg"></a>
              <p>Camisa Off</p>
          </div>
          <div class="nombre">
              <a href="./Formal/pc/m3.html"><img src="./img/formal/m3.jpg"></a>
              <p>Dematerialization</p>
          </div>
          <div class="nombre">
              <a href="./Formal/pc/m4.html"><img src="./img/formal/m4.jpg"></a>
              <p>Camisa La Gioconda</p>
          </div>
          <div class="nombre">
              <a href="./Formal/pc/m5.html"><img src="./img/formal/m5.jpg"></a>
              <p>Camisa Militar</p>
          </div>
          <div class="nombre">
              <a href="./Formal/pc/m6.html"><img src="./img/formal/m6.jpg"></a>
              <p>Camia blanca</p>
          </div>
      </div>
</div>
```
## Resultado
![Página de productos](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/ProductosResultado.jpg)
### - [Ir al índice](#Indice).

***

# Página de productos
```CSS
.row:after {
    content: "";
    display: table;
    clear: both;
}

.column {
    flex: 50%;
    padding: 5%;
}

.nombre {
    width: 16.6%;
    float: left;
    text-align: center;
    color: azure;
    padding: 5px 5px 10px 5px;
}

#section1 {
    background-color: black;
}
````
```HTML
<div id="section1" class="row">
    <div class="column">
        <div class="nombre">
            <a href="./pc/m1.html"><img src="./img/chicos/m1.png"></a>
            <p>Camiseta blanco</p>
        </div>
        <div class="nombre">
            <a href="./pc/m2.html"><img src="./img/chicos/m2.png"></a>
            <p>Camiseta negra</p>
        </div>
        <div class="nombre">
            <a href="./pc/m3.html"><img src="./img/chicos/m3.png"></a>
            <p>Camiseta a rallas</p>
        </div>
        <div class="nombre">
            <a href="./pc/m4.html"><img src="./img/chicos/m4.png"></a>
            <p>Camiseta Negra</p>
        </div>
        <div class="nombre">
            <a href="./pc/m5.html"><img src="./img/chicos/m5.png"></a>
            <p>Camiseta salmon</p>
        </div>
        <div class="nombre">
            <a href="./pc/m6.html"><img src="./img/chicos/m6.png"></a>
            <p>Camiseta color gris</p>
        </div>
    </div>
</div>
```
## Resultado:
![Sección de compra](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/columnas%20de%203.JPG)
### - [Ir al índice](#Indice).

***

# Sección de compra
Es una estructura de dos columnas. En la columna izquierda podemos ver la imagen del producto que queremos comprar, y a la derecha la descripción del producto, junto con las tallas disponibles y el precio.
```CSS
.column2 img {
    width: 50%;
    height: 50%;
    float: right;
}

.column2 {
    width: 50%;
    padding: 4% 7%;
    float: left;
}
```
```HTML
<div id="section1" class="row">
      <div class="column2 img">
          <img src="../img/chicas/m1.png" alt="">
      </div>
      <div class="column2">
          <h1>Camiseta</h1>
          <p>Camiseta de algodón lunar</p>
          <p>Tallas : XS S M L XL</p>
          <p>20 €</p>
      </div>
</div>
```
## Resultado:
![Página de producto](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/CompraResulado.JPG)
### - [Ir al índice](#Indice).
***
# Webgrafía


Menú horizontal : 4 MUCHO

https://www.w3schools.com/css/css_navbar_horizontal.asp

Carrito: 4 MUCHO

https://youtu.be/dSbWJAXQ7cA


Hover: 3 Bastante

https://www.it-swarm-es.com/es/html/cambiar-imagen-al-pasar-el-mouse/942070459/

Font Awesome: 4 MUCHO

https://fontawesome.com/

Poner whatsapp: 4 MUCHO

https://faq.whatsapp.com/general/chats/how-to-use-click-to-chat

Video : 4 MUCHO

https://www.renderforest.com/es/

Productos : 4 MUCHO

https://www.off---white.com/en-es/shopping/man/clothing-shirts

https://www.pampling.com/

https://www.elcorteingles.es/

Personalizar la wiki: 3 BASTANTE

https://github.com/tchapi/markdown-cheatsheet

Colgar la web:

https://www.netlify.com/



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
## - [Transición de imagen al pasar el mouse](#Transición-de-imagen-al-pasar-el-mouse)
## - [Sección de compra](#Sección-de-compra).
## - [Carrito de compras](#Carrito-de-compras).
## - [Media query](#Media-query).
# - [Conclusión](#Conclusión).
## - [Conclusión técnica](#Conclusión-técnica).
## - [Conclusión personal](#Conclusión-personal).
### - [Conclusión personal Arnau](#Conclusión-personal-Arnau).
### - [Conclusión personal Iker](#Conclusión-personal-Iker).
### - [Conclusión personal Julio](#Conclusión-personal-Julio).
# - [Webgrafía](#Webgrafía).

***
# Introducción de el trabajo

Nuestro proyecto se basa en la creación de una pagina web para una tienda de camisetas en Castelldefels, en la web nos han pedido que dispongamos de sus productos con su precio y descripción, su anuncio, su ubicación , que utilizamos los colores de su marca , la creación de un logotipo, y que no utilicemos la fuente Broadway también hemos echo una pagina individual para cada producto.

Our project is the creation of a website for a t-shirt store in Castelldefels, on the web they have asked us to have their products with their price and description, their advertisement, their location, that we use the colors of their brand, the creation of a logo, and that we do not use the Broadway font we have also made an individual page for each product.

El nostre projecte es basa en la creació d'una pàgina web per a una botiga de samarretes, a la web ens han demanat que disposem dels seus productes amb el seu preu i descripció, el seu anunci, la seva ubicació, que utilitzem els colors de la seva marca, la creació d'un logotip, i que no utilitzem la font Broadway.

### - [Ir al índice](#Indice).
***
# Diseño
Estos fue la idea que tuvimos para las paginas.
## Web Principal. 
![diseño1](https://user-images.githubusercontent.com/75489909/118664410-bc5aca00-b7f1-11eb-8df9-d5ff1527450f.JPG)
## Web productos.
![diseño2](https://user-images.githubusercontent.com/75489909/118664426-c086e780-b7f1-11eb-9fea-63a7e2b44dcd.JPG)

### - [Ir al índice](#Indice).
***

# Pagina Principal

## Header
El encabezado tiene la combinación de colores que nos encargaron los dueños de la tienda (#B15AA1 y Negro). En él tenemos el nombre de la tienda junto a su nuevo slogan y logo. Las letras están alineadas en el centro y la imagen a la izquierda para que tengan mayor visibilidad.

```CSS
#header {
    color: black;
    background-color: #B15AA1;
    font-weight: bold;
    font-family: 'Pattaya', sans-serif;
    text-align: center;
    height: 35%;
}

#header h1 {
    font-size: 4vw;
}

#header h3 {
    font-size: 2vw;
}

#header img {
    height: 29.5vh !important;
    width: 15vw;
    float: left;
    position: absolute;
    left: 1%;
}

```
```HTML
<div class="flex row" id="header">
        <div class="column-1">
            <img src="./img/logo/logo3.png" id="icono">
            <h1>ShirtPlanet</h1>
            <h2>Tu tienda de camisetas de confianza</h2>
        </div>
</div>
```
## Resultado 
![headerResultado](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/headerResultado.JPG)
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

En esta pagina hemos decidido que hayan seis productos por fila divididos en dos secciones una de chicos y una de chicas también hemos puesto al final de la pagina un mapa y el video de la tienda en la pagina también tenemos un menú que nos permite ir navegando por las secciones rápidamente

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
En esta sección hemos decido poner tres productos por fila y dividirlo en secciones de chico y chica también les hemos dado unos efectos al pasar el raton por las imágenes y hemos linkeado las imagenes a sus paginas respectivas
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

# Transición de imagen al pasar el mouse
Con esta transición lo que logramos es que cuando el mouse pasa por encima de la imagen la imagen cambia y así se ve el otro lado de el producto
```css

.effect img.image {
    /*type your css here which you want to use for both*/
}

.effect:hover a.image {
    display: none;
}

.effect a.hover {
    display: none;
}

.effect:hover a.hover {
    display: block;
}
```
```HTML
<div class="effect">
 <a href="./pc/f1.html" class="image"><img class="item-image image" src="./img/chicas/m1.png"></a>
 <a href="./pc/f1.html" class="hover"><img class="image hover" src="./img/chicas/m1.2.png"></a>
</div>
```
## Resultado:
![Sección de compra](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/cambio.JPG)
![Sección de compra](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/cambiod1.JPG)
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
# Carrito de compras

Para el carrito de compras hemos utilizado javascript html y css. En el html jemos dado las clases de item para que se reconocieran como los productos y hemos creado la section de el carrioto para que se añadieran al final de la pagina , en el css hemos dado el tamaño a los productos y a los nombres de los productos y con el javascript hemos copiado un codigo que sus funciones son llamar al producto al final de la pagina, sumar el precio de el producto y que desaparezcan al comprarlo. 
```CSS
.item {
    width: 33%;
    height: auto;
}

.item-title {
    text-transform: uppercase;
    text-align: center;
    font-weight: 600;
}

.item-image {
    width: 33%;
}

.item-details {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin: 20px 0px 15px;
}

.item-details>.item-price {
    margin: 0;
}

img {
    border-radius: 10px;
}


/* ? SHOPPING CART */

.shopping-cart-items {
    padding: 5%;
}

.shopping-cart-header {
    border-bottom: 1px solid #ccc;
}

.shopping-cart-image {
    max-width: 80px;
    border-radius: 20px;
}

.shopping-cart-quantity-input {
    max-width: 45px;
    border: 1px solid #ccc;
    border-radius: 5px;
    background: #eee;
    padding: 5px;
}

.shopping-cart-total {
    min-height: 96px;
}
```
```HTML
<div id="section3" class="row column">
 <section class="shopping-cart">
  <div class="container">
   <h1>CARRITO</h1>
   <hr>
    <!-- ? START SHOPPING CART ITEMS -->
   <div class="shopping-cart-items shoppingCartItemsContainer column">
   </div>
    <!-- ? END SHOPPING CART ITEMS -->
    <!-- START TOTAL -->
   <div class="row">
    <div class="col-12">
     <div class="shopping-cart-total d-flex align-items-center">
      <p class="mb-0">Total</p>
      <p class="ml-4 mb-0 shoppingCartTotal">0€</p>
      <button class="btn btn-success ml-auto comprarButton" type="button" data-toggle="modal" data-target="#comprarModal"><p>Comprar</p></button>
    </div>
   </div>
  </div>
 </div>
</div>
```
```JS
const addToShoppingCartButtons = document.querySelectorAll('.addToCart');
addToShoppingCartButtons.forEach((addToCartButton) => {
  addToCartButton.addEventListener('click', addToCartClicked);
});

const comprarButton = document.querySelector('.comprarButton');
comprarButton.addEventListener('click', comprarButtonClicked);

const shoppingCartItemsContainer = document.querySelector(
  '.shoppingCartItemsContainer'
);

function addToCartClicked(event) {
  const button = event.target;
  const item = button.closest('.item');

  const itemTitle = item.querySelector('.item-title').textContent;
  const itemPrice = item.querySelector('.item-price').textContent;
  const itemImage = item.querySelector('.item-image').src;

  addItemToShoppingCart(itemTitle, itemPrice, itemImage);
}

function addItemToShoppingCart(itemTitle, itemPrice, itemImage) {
  const elementsTitle = shoppingCartItemsContainer.getElementsByClassName(
    'shoppingCartItemTitle'
  );
  for (let i = 0; i < elementsTitle.length; i++) {
    if (elementsTitle[i].innerText === itemTitle) {
      let elementQuantity = elementsTitle[
        i
      ].parentElement.parentElement.parentElement.querySelector(
        '.shoppingCartItemQuantity'
      );
      elementQuantity.value++;
      $('.toast').toast('show');
      updateShoppingCartTotal();
      return;
    }
  }

  const shoppingCartRow = document.createElement('div');
  const shoppingCartContent = `
  <div class="row shoppingCartItem">
        <div class="col-6">
            <div class="shopping-cart-item d-flex align-items-center h-100 border-bottom pb-2 pt-3">
                <img src=${itemImage} class="shopping-cart-image">
                <h6 class="shopping-cart-item-title shoppingCartItemTitle text-truncate ml-3 mb-0">${itemTitle}</h6>
            </div>
        </div>
        <div class="col-2">
            <div class="shopping-cart-price d-flex align-items-center h-100 border-bottom pb-2 pt-3">
                <p class="item-price mb-0 shoppingCartItemPrice">${itemPrice}</p>
            </div>
        </div>
        <div class="col-4">
            <div
                class="shopping-cart-quantity d-flex justify-content-between align-items-center h-100 border-bottom pb-2 pt-3">
                <input class="shopping-cart-quantity-input shoppingCartItemQuantity" type="number"
                    value="1">
                <button class="btn btn-danger buttonDelete" type="button">X</button>
            </div>
        </div>
    </div>`;
  shoppingCartRow.innerHTML = shoppingCartContent;
  shoppingCartItemsContainer.append(shoppingCartRow);

  shoppingCartRow
    .querySelector('.buttonDelete')
    .addEventListener('click', removeShoppingCartItem);

  shoppingCartRow
    .querySelector('.shoppingCartItemQuantity')
    .addEventListener('change', quantityChanged);

  updateShoppingCartTotal();
}

function updateShoppingCartTotal() {
  let total = 0;
  const shoppingCartTotal = document.querySelector('.shoppingCartTotal');

  const shoppingCartItems = document.querySelectorAll('.shoppingCartItem');

  shoppingCartItems.forEach((shoppingCartItem) => {
    const shoppingCartItemPriceElement = shoppingCartItem.querySelector(
      '.shoppingCartItemPrice'
    );
    const shoppingCartItemPrice = Number(
      shoppingCartItemPriceElement.textContent.replace('€', '')
    );
    const shoppingCartItemQuantityElement = shoppingCartItem.querySelector(
      '.shoppingCartItemQuantity'
    );
    const shoppingCartItemQuantity = Number(
      shoppingCartItemQuantityElement.value
    );
    total = total + shoppingCartItemPrice * shoppingCartItemQuantity;
  });
  shoppingCartTotal.innerHTML = `${total.toFixed(2)}€`;
}

function removeShoppingCartItem(event) {
  const buttonClicked = event.target;
  buttonClicked.closest('.shoppingCartItem').remove();
  updateShoppingCartTotal();
}

function quantityChanged(event) {
  const input = event.target;
  input.value <= 0 ? (input.value = 1) : null;
  updateShoppingCartTotal();
}

function comprarButtonClicked() {
  shoppingCartItemsContainer.innerHTML = '';
  updateShoppingCartTotal();
}
```
## Resultado:
![Página de producto](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/carrito%20resultado.JPG)
### - [Ir al índice](#Indice).
***
# Media query
 En el Media query hemos decidido hacer que en la pagina principal se vean dos productos por fila , que en las paginas de los productos se vean tres productos por linea y que en las paginas de información de los productos se vea la imagen con la descripción al lado.
```CSS 
@media only screen and (max-width: 750px) {
    /* encabezado */
    #header img {
        height: 9vh !important;
    }
    #header h1 {
        font-size: 6vw;
    }
    #header h3 {
        font-size: 4vw;
    }
    /* imagenes */
    .column img {
        width: 49%;
    }
    #icono {
        height: 5vh;
        width: 10vw;
    }
    .nombre img {
        width: 100%;
    }
    .column2 img {
        width: 100%;
    }
    img {
        height: 30vh !important;
        /*       width: 6vw; */
    }
    /* iframe */
    iframe {
        width: 100%;
        height: 50vw;
    }
    /* columnas */
    .column2 {
        width: 50%;
    }
    /* reglas de texto */
    .column2 h1 {
        font-size: 4vw;
    }
    .column2 p {
        font-size: 4vw;
        display: block;
    }
    .nombre {
        width: 49%;
        float: left;
        text-align: center;
        color: azure;
    }
    #footer h1 {
        font-size: 4.5vw;
    }
    #footer p {
        font-size: 3.25vw;
    }
    /* menú */
}
```
```CSS
@media only screen and (max-width: 750px) {
    /* clear */
    .clear {
        clear: none;
    }
    .clearp {
        clear: both;
    }
    /* clear */
    #header h1 {
        font-size: 4vw;
    }
    #header h2 {
        font-size: 3vw;
    }
    #header img {
        width: 14vw;
    }
    .column img {
        width: 49%;
    }
    .column2 {
        width: 50%;
        padding-right: 10px;
        padding-left: 10px;
    }
    .column2 h1 {
        font-size: 4vw;
    }
    .column2 p {
        font-size: 4vw;
        display: block;
    }
    .column2 img {
        width: 100%;
    }
    iframe {
        width: 100%;
        height: 50vw;
    }
    .nombre {
        width: 33.3%;
        float: left;
        text-align: center;
        color: azure;
        /*         padding: 5px 5px 10px 5px; */
    }
    #footer h1 {
        font-size: 4.5vw;
    }
    #footer p {
        font-size: 3.25vw;
    }
    .nombre img {
        width: 100%;
    }
    #footer h1 {
        font-size: 4.5vw;
    }
    #footer p {
        font-size: 3.25vw;
    }
    #section1 button {
        width: 60%;
    }
    #section2 button {
        width: 60%;
    }
    .items p {
        font-size: small;
    }
}
```

### - [Ir al Índice](#Indice).
***
# Conclusión técnica

Nuestro trabajo ha acabado siendo una pagina web medio funcional debido ha que tenemos una pagina principal con todos los productos divididos entre chicos y chicas un mapa , un enlace ha WhatsApp al correo y a las redes sociales , también tenemos diferentes paginas según el estilo de la ropa que quiera nuestro cliente también dividido entre hombre y mujer y diferentes paginas para cada producto en exclusiva, también hemos intentado tener un carrito medio funcional el cual llama al producto el cual quieres comprar y añade el precio pero no esta en pleno funcionamiento todavía.
Nosotros sabemos que nuestra web no es funcional al completo debido a que nuestra falta de conocimiento por ejemplo como hemos comentado el carro no esta bien ya que si sales de la pagina en la que estas comprando se borra el cache y no se registran las compras , tampoco hay método de pago pero con mas conocimiento, tiempo y investigación sobre el tema nos hubiera gustado aplicar , también creemos que hay algunos errores que no hemos sabido solucionar de el todo como por ejemplo el media query que a simple vista no esta mal pero si te vas fijando hay pequeños detalles que podríamos haber solucionado o mejorado , también nos hubiera gustado tener una pagina mas interactiva en la cual poder aplicar descuentos y otras cosas que tienen las tiendas en sus webs, también nos hubiera gustado tener el código mas organizado.
### - [Ir al índice](#Indice).
***
 # Conclusión Personal

# Conclusión personal Arnau

Personalmente este trabajo me ha parecido una vía de aprender mas sobre la creación de una web, he aprendido ha hacer varias cosas con los diferentes códigos que hemos utilizado como el carrito , también he aprendido bastante sobre el uso de GitHub y muchas de sus funciones , sobre todo he aprendido ha investigar para encontrar información y saber aplicarla y que se tiene que ser muy tranquilo por ejemplo en el carro tardamos como unos cuatro días en tenerlo medio funcional y aplicarle los estilos que hemos escogido en la web, también he aprendido a mediar con los compañeros y ha unir ideas para encontrar la solución ha distintos problemas, pero también nos me he dado cuenta de otras cosas que hemos aprendido durante el curso que también nos han servido como por ejemplo la planificación o algunos elementos de HTML y CSS que había aprendido durante el curso.

# Conclusión personal Iker

Yo creo que este trabajo me ha servido para aprender mucho acerca de el desarrollo de una pagina web , por ejemplo me he dado cuenta que diseñando la web y organizándome las cosas salen mejor que hacerlo improvisado y también se acaba ganando y aprovechando el tiempo al máximo también he aprendido a buscar soluciones con mis compañeros y a poner en común nuestras ideas para así mejorar y rectificar los defectos que nos han surgido.
 
# Conclusión personal Julio

Este trabajo me ha servido para aprender muchas cosas para hacer las paginas web mas dinámicas y mas interactivas como por ejemplo he aprendido ha hacer que cuando el raton le pase por encima de una foto la foto cambie al instante y también he aprendido a coordinarme mejor con los compañeros ya que cuando hacíamos el código teníamos que irnos comunicando los cambios y ponernos de acuerdo con todo lo que haciamos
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

Colgar la web: 4 MUCHO

https://www.netlify.com/

### - [Ir al índice](#Indice).

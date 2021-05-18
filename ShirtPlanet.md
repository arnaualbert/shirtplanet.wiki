<p><img src="https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/portada.JPG"600">
</p>

***

## Indice
## - [Diseño](#diseño).
## - [Pagina Principal](#pagina-principal).
## - [Barra de navegación](#Barra-de-navegación).
## - [Mapa](#mapa).
## - [Footer](#footer).
## - [Página de productos](#Página-de-productos).
## - [Sección de compra](#Sección-de-compra).
## - [Página de producto](#Página-de-producto).

***

# Diseño
![diseño1](https://user-images.githubusercontent.com/75489909/118664410-bc5aca00-b7f1-11eb-8df9-d5ff1527450f.JPG)
![diseño2](https://user-images.githubusercontent.com/75489909/118664426-c086e780-b7f1-11eb-9fea-63a7e2b44dcd.JPG)

***

# Pagina Principal

# Header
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
    <div class="navbar">
        <a href="#header"><i class="fas fa-arrow-up"></i></a>
        <a href="#section1"><i class="fas fa-male"></i></a>
        <a href="#section2"><i class="fas fa-female"></i></a>
        <a href="./Frikie/index.html">Friki</a>
        <a href="./Formal/index.html">Formal</a>
        <a href="./Informal/index.html">Informal</a>
    </div>
```
## Resultado 
![headerResultado](https://user-images.githubusercontent.com/75489909/118665331-82d68e80-b7f2-11eb-8119-7dd8cebeda40.jpg)

***

# Barra de navegación
Para la barra de navegacion decidimos usar una barra de navegación de la pagina https://www.w3schools.com/css/css_navbar_horizontal.asp llamado : Sticky Navbar , lo que hicimos nosotros fue modificarlo dando-le los colores de la empresa de camisetas que nos dijeron para asi tenerlo adequado a la web , tambien le añadimos una “funcion” para que el desplazamiento sea “suave” es decir que sea mas lento eso lo hicimos con el html{scroll-behabvior: smooth;}, tambien le añadimos los iconos de font aweasome de la flecha hacia arriba , el hombre y la mujer para indicar los generos y en las paginas secundarias tambien añadimos el icono de la casa para que se diriga ha la casa principal.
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
![Barra de navegación](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/Menu%20de%20navegacin.JPG)
´´´HTML
 <div class="navbar">
        <a href="#header"><i class="fas fa-arrow-up"></i></a>
        <a href="#section1"><i class="fas fa-male"></i></a>
        <a href="#section2"><i class="fas fa-female"></i></a>
        <a href="./Frikie/index.html">Friki</a>
        <a href="./Formal/index.html">Formal</a>
        <a href="./Informal/index.html">Informal</a>
    </div>
´´´
![Barra de navegación](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/MenunavHTML.jpg)
## Resultado:
![Barra de navegación](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/MenuResultado.jpg)

***

# Mapa
En el mapa estamos indicando la ubicación de la tienda física de Shirt Planet para ello fuimos a Google Maps al apartado de compartir ubicación, después dimos insertar codigo y lo insertamos en nuestra web , para el tamaño creamos la etiqueta iframe y le dimos las propiedades para que quede alargado y bajo.
## CSS:
![Mapa](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/mapaCSS.jpg)
## HTML:
![Mapa](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/MapaHTML.jpg)
## Resultado:
![Mapa](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/MapaResultado.jpg)


***

# Footer
Con el footer lo que hemos querido hacer es facilitar las redes sociales de la tienda online: instagram, twitter, whatsapp y correo electrónico para atender a las preguntas o peticiones de los clientes. La estructura que hemos utilizado es de una fila para el título y dos columnas en las que poner las redes sociales junto a sus iconos, cada red social tiene una.
## CSS:
![Footer](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/Footer.jpg)
## HTML:
![Footer](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/FooterHTMl.jpg)
## Resultado:
![Footer](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/FooterResultado.jpg)

***

# Página de productos
Es una estructura de dos columnas. En la columna izquierda podemos ver la imagen del producto que queremos comprar, y a la derecha la descripción del producto, junto con las tallas disponibles y el precio.
## Sección 1
## CSS:
![Página de productos](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/.column.jpg)
![Página de productos](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/.columnimg.jpg)
![Página de productos](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/ProductosCSS.jpg)
## HTML:
![Página de productos](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/ProductosHTMS.jpg)
## Resultado
![Página de productos](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/ProductosResultado.jpg)

***

# Sección de compra
## CSS:
![Sección de compra](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/Productos2CSS.jpg)
## HTML:
![Sección de compra](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/Productos2HTML.jpg)
## Resultado:
![Sección de compra](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/Productos2Resultado.jpg)

***

# Página de producto
## CSS:
![Página de producto](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/compraCSS.JPG)
## HTML:
![Página de producto](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/comprahtml.JPG)
## Resultado:
![Página de producto](https://github.com/arnaualbert/shirtplanet/blob/main/img%20documentacion/CompraResulado.JPG)

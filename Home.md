# Práctica 1 - Web Scraping

### Integrantes
- DIEGO CASTILLO CARRIÓN
- CARLOS HERNÁNDEZ MARTÍNEZ

### Descripción

Ejercicio de Web scraping realizado sobre el sitio web: [properati.com](https://www.properati.com.ec/). En este sitio web se publican anuncios de ventas y alquileres de bienes inmuebles.

El objetivo de este ejercicio es extraer la información más importante de los anuncios de ventas de bienes inmuebles en la ciudad de Quito en Ecuador con el fin de realizar análisis descriptivos que permitan determinar los aspectos más importantes de las ventas de inmuebles, como por ejemplo, el precio de venta según la ubicación, área y número de habitaciones de un inmueble.

Por ello, Utilizando herramientas como Jupiter y el lenguaje de programación Python se extrajo del sitio web indicado los siguientes campos:
* Descripción
* Precio
* Tipo
* Ubicación
* Fecha de publicación
* Área
* Núm. habitaciones

### Entregable
Los verificables de esta práctica se encuentran en el siguiente [repositorio](https://github.com/difercast/web_scraping) y se distribuyen de la siguiente manera:

    data/
    src/
    README.md 
    web_scraping.pdf

Dentro del directorio `data/` se encuentran los archivos resultantes del ejercicio de web scraping realizado:
* __casas.csv__ Que contiene el resultado del web scraping realizado sobre la página web descrita.
* __robots.txt__ Archivo Robots.txt obtenido desde el sitio web consultado.

En el directorio `src/` se encuentra el archivo `scraper.py` que contiene el código en lenguaje python utilizado para realizar el scraping de la página seleccionada.

Por último, en el archivo `README.md` y `web_scraping.pdf` se contestan las preguntas planteadas en el enunciado de la práctica.


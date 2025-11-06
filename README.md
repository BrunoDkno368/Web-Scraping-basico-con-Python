
🧠 Web Scraping con Python

📖 ¿Qué es el Web Scraping?

El Web Scraping es una técnica que permite extraer información de páginas web de forma automática.
En lugar de copiar y pegar datos manualmente, utilizamos código (normalmente en Python) para:

Enviar una solicitud (request) a una página web.

Descargar el contenido HTML.

Analizar (parsear) ese HTML para extraer los datos relevantes (como tablas, precios, nombres, fechas, etc.).

Guardar los datos en un formato útil, como CSV, Excel o una base de datos.

⚙️ Herramientas principales utilizadas
----------------------------------------------
**Librería de uso principal**

**requests**	Descargar el contenido HTML de la web

**BeautifulSoup (bs4)**	Analizar y extraer datos del HTML

**pandas**	Organizar y guardar los datos extraídos

**time / random**	Controlar los tiempos entre requests para evitar bloqueos

**selenium**	Navegar webs dinámicas (con JavaScript)

🚀 Mini Proyecto: Extracción de datos de libros
----------------------------------------
Objetivo:
Extraer los títulos, precios y disponibilidad de libros de la página 👉 books.toscrape.com

Esta web fue creada especialmente para practicar scraping de manera legal y segura, ideal para aprendizaje.

🔍 Metodología aplicada
-----------------------------------
Extracción de datos:
Se utilizó la librería requests para conectarse a la web y descargar su contenido HTML.

Análisis del HTML:
Con BeautifulSoup se identificaron los elementos HTML que contienen los datos deseados (título, precio, disponibilidad).

Almacenamiento de datos:
La información recolectada se organizó en un DataFrame con pandas y se exportó a un archivo CSV.

Scraping en múltiples páginas:
Se automatizó el proceso para recorrer varias páginas del sitio (page-2.html, page-3.html, etc.), recolectando datos de todas ellas.

📊 Resultados obtenidos
----------------------------------
Se generó un dataset estructurado con las siguientes columnas:

Título	Precio	Disponibilidad
A Light in the Attic	£51.77	In stock
Tipping the Velvet	£53.74	In stock
Soumission	£50.10	In stock
Sharp Objects	£47.82	In stock
...	...	...

El archivo final se exportó como:
📁 libros_todas_paginas.csv

🧾 Conclusiones del proyecto
----------------------------------
Se comprendió el proceso completo de Web Scraping con Python.

Se logró la extracción masiva de datos de varias páginas web.

Se estructuró la información en un formato adecuado para análisis posteriores (ETL / EDA).

💡 Aplicaciones reales
-------------------------------------------
Seguimiento de precios de productos.

Monitoreo de reseñas o publicaciones.

Recolección de datos para estudios de mercado o análisis de tendencias.

🧰 Tecnologías utilizadas
-------------------------------------
Python 3

Google Colab

requests

BeautifulSoup (bs4)

pandas

:running: Proximos pasos
--------------------------------
Implmentar el web scraping en un prooyecto que contenga ETL y EDA 

Visualizacion en Power bi

👨‍💻 Autor

Bruno Roberto Argañaraz

📎 LinkedIn : https://www.linkedin.com/in/bruno-argañaraz-726a4a199/

:mailbox:  Email : bruno.r.arganaraz@gmail.com

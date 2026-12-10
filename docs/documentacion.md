# Documentación del Proyecto: Sitio Web "The Bear"

**Equipo:** Programacacos  
**Materia:** Programación Web 1  
**Proyecto:** Página web y menú digital para restaurante  

---

## 1. Idea general y diseño previo

Para el proyecto elegimos hacer el sitio web y menú digital del restaurante **The Bear**, inspirado en el restaurante de la serie ubicada en el barrio de River North, Chicago (`666 N. Orleans St.`). La idea fue combinar la esencia del local original de sándwiches (*The Original Beef*) con la etapa más formal del restaurante, ofreciendo platos fuertes, postres, bebidas y paquetes dentro de una interfaz limpia y fácil de recorrer.

Antes de pasar al código armamos los bocetos de las cuatro pantallas en **Wireframe.cc** y definimos tres reglas base para cumplir con los requisitos y restricciones de la materia:

1. **Cero librerías o frameworks externos:** Todo el maquetado y diseño responsivo tenía que resolverse únicamente con etiquetas semánticas de HTML5 y hojas de estilo CSS3 hechas por nosotros (sin Bootstrap, Tailwind, fuentes externas ni scripts de terceros).
2. **Separación de estilos globales y específicos:** Como las cuatro páginas comparten el mismo encabezado y pie de página, decidimos crear un archivo general (`css/styles.css`) para la estructura base y una hoja de estilo independiente para cada vista (`inicio.css`, `menu.css`, `galeria.css` y `promociones.css`). Así evitamos tener un solo archivo CSS gigante y difícil de mantener.
3. **Privacidad y SEO:** En el `<head>` de todas las páginas incluimos metadatos propios de cada sección (`description`, `keywords`, `robots` y `author`) junto con el ícono de la pestaña (`logo.png`). En el `<footer>` cuidamos incluir únicamente datos del restaurante, el nombre del equipo, la materia y la leyenda de derechos de autor, sin poner información personal ni privada.

### Organización de carpetas del proyecto

```text
ProyectoProgramacionWeb1/
├── index.html
├── README.md
├── css/
│   ├── styles.css
│   ├── inicio.css
│   ├── menu.css
│   ├── galeria.css
│   └── promociones.css
├── docs/
│   ├── documentacion.md
│   ├── documentacion.pdf
│   └── img/
│       ├── wireframe_inicio.png
│       ├── wireframe_menu.png
│       ├── wireframe_galeria.png
│       └── wireframe_promociones.png
├── img/
│   ├── inicio/
│   ├── menu/
│   ├── galeria/
│   └── promociones/
└── pages/
    ├── menu.html
    ├── galeria.html
    └── promociones.html
```

---

## 2. Maquetado previo de las páginas (Wireframes)

Los bocetos previos de las cuatro secciones se realizaron en `wireframe.cc`. En todas las vistas mantuvimos la misma estructura base en el `body` usando `display: flex; flex-direction: column; min-height: 100vh;` y `main { flex: 1; }`, con el fin de que el pie de página siempre quede al fondo de la ventana.

Para el encabezado (`#encabezado`) utilizamos `display: grid` con tres columnas (`1fr auto 1fr`): en la primera va el contenedor del logo con el nombre del restaurante y en la columna central va la barra `<nav>`. Dejar la tercera columna libre nos sirvió para que los enlaces de navegación quedaran centrados respecto al ancho total de la pantalla.

### Enlaces a los maquetados en línea

- **Página principal (Inicio):** https://wireframe.cc/k4UpjF
- **Menú de comida:** https://wireframe.cc/rJvu7k
- **Galería:** https://wireframe.cc/0Xgx4l
- **Promociones (Ofertas):** https://wireframe.cc/6afutv

---

### 2.1 Página principal (`index.html`)

- **Enlace del boceto:** https://wireframe.cc/k4UpjF

Se diseñó como punto de entrada para presentar el restaurante, mostrar reseñas de comensales y críticos, enlazar a las otras tres secciones del sitio y responder preguntas frecuentes antes de visitar el lugar.

![Maquetado previo de la página de Inicio](img/wireframe_inicio.png)

- **Presentación (`#principal`):** Hecha con Flexbox para alinear la fotografía principal del local (con sombra `box-shadow`) a la izquierda y el bloque de texto (*¿Quiénes somos?*) a la derecha.
- **Reseñas (`#reviews`) y Tarjetas destacadas (`#fotos`):** Ambas secciones usan CSS Grid de 3 columnas iguales (`repeat(3, 1fr)`) con un ancho máximo de `1100px` centrado.
- **Preguntas frecuentes (`#faq`):** Distribuida en 2 columnas (`1fr 1.2fr`), dejando el título y descripción a la izquierda y la lista de preguntas apiladas con Flexbox a la derecha.

---

### 2.2 Menú de comida (`pages/menu.html`)

- **Enlace del boceto:** https://wireframe.cc/rJvu7k

El menú muestra los productos organizados por categoría mediante bloques `<section>` separados por una línea horizontal (`<hr>`): **Platos Fuertes**, **Postres**, **Bebidas** y **Paquetes**.

![Maquetado previo de la página de Menú](img/wireframe_menu.png)

- Cada categoría usa `.contenedorPlatillos` con `grid-template-columns: repeat(4, 1fr)`.
- Dentro de cada `.tarjetaPlatillo` usamos Flexbox en columna con imagen cuadrada (`aspect-ratio: 1 / 1`), título, precio en cursiva, descripción breve con `flex: 1` y el renglón inferior de tamaños disponibles (Chico, Mediano y Grande con su precio correspondiente).

---

### 2.3 Galería (`pages/galeria.html`)

- **Enlace del boceto:** https://wireframe.cc/0Xgx4l

Se planteó como un mosaico visual limpio sin saturarlo de texto, usando etiquetas semánticas `<figure>` con su atributo `alt` descriptivo en cada fotografía:

![Maquetado previo de la página de Galería](img/wireframe_galeria.png)

- Cuadrícula `.galeriaCont` de 3 columnas (`repeat(3, 1fr)`) con separación de `20px`.
- Incluye 12 fotografías cuadradas (`aspect-ratio: 1 / 1`) repartidas en cuatro temas: instalaciones del restaurante (salón, cocina abierta y barra), platillos destacados, eventos especiales y momentos del equipo durante el servicio.

---

### 2.4 Promociones (`pages/promociones.html`)

- **Enlace del boceto:** https://wireframe.cc/6afutv

Tal como se definió desde el maquetado en `wireframe.cc`, en la vista de ofertas agrupamos las promociones en dos categorías (**Comida** y **Postres y Bebidas**) con una barra de desplazamiento horizontal debajo de cada fila:

![Maquetado previo de la página de Promociones](img/wireframe_promociones.png)

- El contenedor `.contenedorPromos` utiliza `display: flex` con `overflow-x: scroll`, mientras que cada `.tarjetaPromo` mantiene un ancho fijo de `345px` (`270px` en celulares) para recorrer las tarjetas lateralmente usando únicamente CSS, sin depender de JavaScript.

---

### 2.5 Diseño responsivo

Agregamos puntos de quiebre con `@media` queries según las necesidades de cada vista:
- **Hasta `992px` (tabletas):** las cuadrículas de 4 columnas del menú y de 3 columnas de la galería pasan a 2 columnas.
- **Hasta `768px`:** las secciones de reseñas, tarjetas destacadas y FAQ de la página de inicio pasan a 1 sola columna.
- **Hasta `576px` (teléfonos):** el menú y la galería pasan a 1 columna y las tarjetas de promociones reducen su ancho para adaptarse a pantallas pequeñas.

---

## 3. Paleta de colores

Elegimos una paleta sobria en blanco y escala de grises, siguiendo el mismo contraste limpio de los maquetados. Tomamos esta decisión porque va de acuerdo con la estética minimalista del restaurante *The Bear* y hace que las fotografías de los platillos y del local resalten sin competir con fondos llamativos.

| Uso en el sitio | Valor en CSS | Hexadecimal aprox. |
| :--- | :--- | :--- |
| Fondo principal de las páginas | Blanco por defecto | `#FFFFFF` |
| Texto del pie de página | `white` | `#FFFFFF` |
| Títulos principales (`h1`, `h2` de FAQ, `h3` de tarjetas y precios) | `#222` | `#222222` |
| Citas en la sección de reseñas | `#333` | `#333333` |
| Fondo del pie de página (`footer`) | `rgb(59, 59, 59)` | `#3B3B3B` |
| Subtítulos de categorías y descripciones de tarjetas | `#444` | `#444444` |
| Textos secundarios (tamaños de platillos y cargo de autores) | `#666` | `#666666` |
| Respuestas dentro de la sección de FAQ | `#777` | `#777777` |
| Texto de derechos de autor en el footer | `rgb(149, 149, 149)` | `#959595` |
| Líneas separadoras (`<hr>`) en categorías de menú y ofertas | `#999` | `#999999` |
| Líneas separadoras generales en inicio | `black` | `#000000` |
| Color de respaldo en contenedores de imágenes | `#d9d9d9` | `#D9D9D9` |

---

## 4. Tipografía seleccionada

En `css/styles.css` declaramos la siguiente pila tipográfica para todo el sitio:

```css
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
```

**Motivo de la elección:**  
Buscábamos una letra *sans-serif* limpia, moderna y fácil de leer tanto en descripciones cortas como en precios. Al usar fuentes nativas del sistema evitamos importar archivos externos (como Google Fonts), cumpliendo con la restricción de no apoyarnos en recursos externos y logrando que la página cargue de inmediato.

**Escala de tamaños con `rem`:**  
Configuramos `html { font-size: 10px; }` para que `1rem` equivalga exactamente a `10px` y fuera más directo calcular las medidas:
- Texto base del `body`: `1.6rem` (`16px`).
- Encabezado de FAQ: `3.6rem` (`36px`).
- Títulos principales de página (`.tituloPagina`): `3.2rem` (`32px`).
- Títulos de tarjetas destacadas/promociones y precios del menú: `2rem` (`20px`, usando cursiva `italic` en los precios para distinguirlos rápido).
- Subtítulos de categoría (`h2`): `1.8rem` (`18px`).
- Nombres de platillos y preguntas del FAQ (`h3`): `1.7rem` (`17px`).
- Descripciones de platillos: `1.4rem` (`14px`).
- Renglón de tamaños disponibles: `1.25rem` (`12.5px`).

---

## 5. Cambios de diseño, errores y omisiones corregidos en el desarrollo

Comparando los maquetados originales de `wireframe.cc` y los primeros commits contra la versión final del sitio, estos fueron los ajustes y correcciones que realizamos durante el desarrollo:

1. **Adición del enlace "Inicio" y simplificación de la barra de navegación:**  
   En los cuatro bocetos de `wireframe.cc` solo habíamos colocado los enlaces *Menu*, *Galeria* y *Promociones* en el encabezado, pensando que el usuario volvería al inicio dando clic en el logo. Además, al pasar el primer `index.html` a código usamos una lista `<ul><li>`, cuyas viñetas y márgenes por defecto complicaban el centrado. Finalmente quitamos la lista `<ul>`, dejamos enlaces `<a>` directos con Flexbox y agregamos explícitamente la opción **Inicio** en la barra de todas las páginas.

2. **Omisión en el boceto del Menú (categoría Paquetes, nombres de platillos y tamaños):**  
   En el maquetado inicial del menú (`wireframe.cc/rJvu7k`) solo habíamos dibujado tres secciones (*Platos Fuertes*, *Postres* y *Bebidas*) y las tarjetas únicamente mostraban foto, precio y descripción. Al revisar nuevamente el documento de requisitos vimos que faltaba la subsección obligatoria de **Paquetes** y detallar los **tamaños disponibles (Chico, Mediano y Grande)** con sus precios. En la implementación final agregamos el título `<h3>` de cada producto, el renglón de tamaños y la cuarta sección `#paquetes`.

3. **Unificación de nombres de clases e IDs a `camelCase`:**  
   En las primeras pruebas de código mezclamos selectores con guiones y mayúsculas iniciales (`logo-cont`, `#Navegacion`, `footer-p`, `footer-t`, `footer-copy`). Para evitar errores al escribir las hojas de estilo de las demás páginas, renombramos todas las clases e IDs a formato `camelCase` (`logoCont`, `#navegacion`, `footerPrincipal`, `footerEquipo`, `footerCopyright`).

4. **Ajuste del pie de página e íconos de redes sociales:**  
   En el primer borrador HTML pusimos las redes sociales como enlaces de texto en una tercera columna separada, lo cual no coincidía con el diseño del maquetado. Se corrigió la distribución del `footer` para respetar el boceto original, colocando los íconos gráficos en PNG (*Instagram*, *Facebook* y *X/Twitter*) justo debajo de la dirección del restaurante.

5. **Reorganización de la carpeta de imágenes:**  
   Inicialmente habíamos contemplado una sola carpeta (`imagen/logorestaurante.png`), pero al reunir más de 35 fotografías para platillos, galería y promociones decidimos cambiarla por `img/` dividida en subcarpetas por sección (`inicio/`, `menu/`, `galeria/` y `promociones/`).

6. **Transición de medidas fijas en `px` a unidades `rem`:**  
   Empezamos probando tamaños de fuente en píxeles en la sección principal, pero antes de maquetar las tarjetas y el menú agregamos `html { font-size: 10px; }` en `styles.css` para trabajar la escala tipográfica con `rem` de manera uniforme.

7. **Proporción uniforme de fotografías y unificación de dirección:**  
   Al integrar fotografías reales de distintas dimensiones, aplicamos `aspect-ratio: 1 / 1` (en menú y galería) y `height: 220px` (en tarjetas horizontales) junto con `object-fit: cover` para evitar que las imágenes se deformaran o descuadraran las filas. Por último, corregimos una diferencia en el domicilio del restaurante entre el texto de bienvenida y el pie de página, unificándolo en todas las vistas como `666 N. Orleans St., Chicago`.

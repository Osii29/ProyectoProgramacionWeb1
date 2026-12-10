# Documentación del Proyecto: Sitio Web "The Bear"

**Equipo:** Programacacos  
**Materia:** Programación Web 1  
**Proyecto:** Página web y menú digital para restaurante  

---

## 1. Idea general y diseño previo

Para el proyecto elegimos hacer el sitio web y menú digital del restaurante **The Bear**, inspirado en el restaurante de la serie ubicada en el barrio de River North, Chicago. La idea fue combinar la esencia del local original de sándwiches (*The Original Beef*) con la etapa más formal del restaurante, ofreciendo platos fuertes, postres, bebidas y paquetes dentro de una interfaz limpia y fácil de recorrer.

Antes de empezar a escribir el código definimos tres reglas base para cumplir con los requisitos y restricciones de la materia:

1. **Cero librerías o frameworks externos:** Todo el maquetado y diseño responsivo tenía que resolverse únicamente con etiquetas semánticas de HTML5 y hojas de estilo CSS3 hechas por nosotros (sin Bootstrap, Tailwind, fuentes externas ni scripts de terceros).
2. **Separación de estilos globales y específicos:** Como las cuatro páginas comparten el mismo encabezado y pie de página, decidimos crear un archivo general (`css/styles.css`) para la estructura base y una hoja de estilo independiente para cada vista (`inicio.css`, `menu.css`, `galeria.css` y `promociones.css`). Así evitamos tener un solo archivo CSS gigante y difícil de leer.
3. **Privacidad y SEO:** En el `<head>` de todas las páginas incluimos metadatos propios de cada sección (`description`, `keywords`, `robots` y `author`) junto con el ícono de la pestaña (`logo.png`). En el `<footer>` cuidamos incluir únicamente datos ficticios/públicos del restaurante, el nombre del equipo, la materia y la leyenda de derechos de autor, sin poner datos personales.

### Organización de carpetas acordada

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
│   └── documentacion.md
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

## 2. Maquetado de las páginas

En las cuatro vistas mantuvimos la misma base en el `body` usando `display: flex; flex-direction: column; min-height: 100vh;` y `main { flex: 1; }`, con el fin de que el pie de página siempre quede pegado hasta abajo sin importar cuánto contenido tenga la sección.

Para el encabezado (`#encabezado`) utilizamos `display: grid` con tres columnas (`1fr auto 1fr`): en la primera va el contenedor del logo con el nombre del restaurante y en la columna central va la barra `<nav>`. Dejar la tercera columna libre nos sirvió para que los enlaces de navegación quedaran centrados respecto al ancho total de la pantalla y no empujados por el tamaño del logo.

### 2.1 Página principal (`index.html`)

Se diseñó como punto de entrada para presentar el restaurante, dar confianza con reseñas de comensales, enlazar a las otras tres secciones del sitio y responder dudas básicas antes de visitar el lugar.

```text
+-------------------------------------------------------------------+
| [Logo] The Bear        Inicio | Menú | Galería | Promociones      |
+-------------------------------------------------------------------+
|  +---------------------------+   ¿Quiénes somos?                  |
|  |   Imagen fachada local    |   Descripción general del          |
|  |      (contenido1.png)     |   restaurante en Chicago.          |
|  +---------------------------+                                    |
+-------------------------------------------------------------------+
|  [ Reseña 1 ]            [ Reseña 2 ]            [ Reseña 3 ]     |
|  Cita + Avatar           Cita + Avatar           Cita + Avatar    |
+-------------------------------------------------------------------+
|  ---------------------------------------------------------------  |
|  [ Tarjeta Menú ]        [ Tarjeta Galería ]     [ Tarjeta Promo ]|
|  Foto + texto + link     Foto + texto + link     Foto + texto+link|
|  ---------------------------------------------------------------  |
+-------------------------------------------------------------------+
|  FAQ (Título e intro)    |  Pregunta 1 y respuesta                |
|                          |  Pregunta 2 y respuesta                |
|                          |  Pregunta 3 y respuesta                |
+-------------------------------------------------------------------+
|  Footer: Dirección + Redes               Equipo + Materia         |
|                       © Derechos reservados                       |
+-------------------------------------------------------------------+
```

- **Presentación (`#principal`):** Hecha con Flexbox para alinear verticalmente la fotografía principal (con sombra `box-shadow`) a la izquierda y el bloque de texto a la derecha.
- **Reseñas (`#reviews`) y Tarjetas destacadas (`#fotos`):** Ambas secciones usan CSS Grid de 3 columnas iguales (`repeat(3, 1fr)`) con un ancho máximo de `1100px` centrado.
- **Preguntas frecuentes (`#faq`):** Distribuida en 2 columnas (`1fr 1.2fr`), dejando el encabezado de la sección a la izquierda y la lista de preguntas apiladas con Flexbox a la derecha.

### 2.2 Menú de comida (`pages/menu.html`)

El menú se dividió en cuatro bloques `<section>` identificados por categoría: **Platos Fuertes**, **Postres**, **Bebidas** y **Paquetes**.

```text
+-------------------------------------------------------------------+
|                            Menú (H1)                              |
+-------------------------------------------------------------------+
|  Categoría (Platos Fuertes / Postres / Bebidas / Paquetes)        |
|  ---------------------------------------------------------------  |
|  +-------------+  +-------------+  +-------------+  +-----------+ |
|  | Foto (1:1)  |  | Foto (1:1)  |  | Foto (1:1)  |  | Foto(1:1) | |
|  | Nombre      |  | Nombre      |  | Nombre      |  | Nombre    | |
|  | $Precio     |  | $Precio     |  | $Precio     |  | $Precio   | |
|  | Descripción |  | Descripción |  | Descripción |  | Descrip.  | |
|  | Tamaños     |  | Tamaños     |  | Tamaños     |  | Tamaños   | |
|  +-------------+  +-------------+  +-------------+  +-----------+ |
+-------------------------------------------------------------------+
```

- Cada categoría usa `.contenedorPlatillos` con `grid-template-columns: repeat(4, 1fr)`.
- Dentro de cada `.tarjetaPlatillo` usamos Flexbox en columna con `flex: 1` en la descripción para que el renglón de tamaños (Chico, Mediano y Grande con sus precios) quede alineado a la misma altura entre tarjetas vecinas aunque una descripción sea un poco más larga que otra.

### 2.3 Galería (`pages/galeria.html`)

Se planteó como un mosaico visual limpio sin saturarlo de texto, usando etiquetas `<figure>` con su atributo `alt` descriptivo en cada imagen:

- Cuadrícula `.galeriaCont` de 3 columnas (`repeat(3, 1fr)`) con separación de `20px`.
- Incluye 12 fotografías cuadradas (`aspect-ratio: 1 / 1`) repartidas en cuatro temas: instalaciones del restaurante (salón, cocina abierta y barra), platillos destacados, eventos especiales y momentos del equipo durante el servicio.

### 2.4 Promociones (`pages/promociones.html`)

Para no repetir exactamente la misma cuadrícula estática del menú, en la página de ofertas agrupamos las promociones en dos categorías (**Comida** y **Postres y Bebidas**) y armamos un contenedor deslizable horizontalmente usando solo CSS:

```text
+-------------------------------------------------------------------+
|                           Ofertas (H1)                            |
+-------------------------------------------------------------------+
|  Categoría (Comida / Postres y Bebidas)                           |
|  ---------------------------------------------------------------  |
|  +-------------------+  +-------------------+  +----------------+ |
|  | Imagen (220px)    |  | Imagen (220px)    |  | Imagen (220px) | |
|  | Título promo      |  | Título promo      |  | Título promo   | |
|  | Condiciones/cupón |  | Condiciones/cupón |  | Condiciones    | |
|  | Ver más ->        |  | Ver más ->        |  | Ver más ->     | |
|  +-------------------+  +-------------------+  +----------------+ |
|  <================= barra desplazamiento (overflow-x) ==========> |
+-------------------------------------------------------------------+
```

- El contenedor `.contenedorPromos` utiliza `display: flex` con `overflow-x: scroll`, mientras que cada `.tarjetaPromo` mantiene un ancho fijo de `345px` (`270px` en celulares) para poder recorrer las promociones lateralmente sin necesidad de JavaScript.

### 2.5 Diseño responsivo

Agregamos puntos de quiebre con `@media` queries según las necesidades de cada vista:
- Hasta `992px` (tabletas): las cuadrículas de 4 columnas del menú y de 3 columnas de la galería pasan a 2 columnas.
- Hasta `768px`: las secciones de reseñas, tarjetas destacadas y FAQ de la página de inicio pasan a 1 sola columna.
- Hasta `576px` (teléfonos): el menú y la galería pasan a 1 columna y las tarjetas de promociones reducen su ancho para caber cómodamente en pantalla.

---

## 3. Paleta de colores

Elegimos una paleta sobria en blanco y escala de grises. Tomamos esta decisión porque va de acuerdo con la estética minimalista del restaurante *The Bear* (paredes claras, cocina de acero, uniforme blanco y fachada oscura) y además hace que los colores reales de la comida resalten mucho más sin chocar con fondos llamativos.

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
Buscábamos una letra *sans-serif* limpia, moderna y fácil de leer tanto en descripciones cortas como en precios. Al usar fuentes nativas del sistema evitamos importar archivos externos (como Google Fonts), cumpliendo estrictamente con la restricción de no apoyarnos en recursos externos y logrando que la página cargue de inmediato.

**Escala de tamaños con `rem`:**  
Configuramos `html { font-size: 10px; }` para que `1rem` equivalga exactamente a `10px` y fuera mucho más directo calcular los tamaños:
- Texto base del `body`: `1.6rem` (`16px`).
- Encabezado de FAQ: `3.6rem` (`36px`).
- Títulos principales de página (`.tituloPagina`): `3.2rem` (`32px`).
- Títulos de tarjetas destacadas/promociones y precios del menú: `2rem` (`20px`, usando cursiva `italic` en los precios para distinguirlos rápido del título).
- Subtítulos de categoría (`h2`): `1.8rem` (`18px`).
- Nombres de platillos y preguntas del FAQ (`h3`): `1.7rem` (`17px`).
- Descripciones de platillos: `1.4rem` (`14px`).
- Renglón de tamaños disponibles: `1.25rem` (`12.5px`).

---

## 5. Cambios de diseño, errores y omisiones corregidos en el desarrollo

A lo largo de los commits fuimos detectando varios detalles de organización, estilo y requisitos que tuvimos que ajustar sobre la marcha:

1. **Unificación de nombres de clases e IDs a `camelCase`:**  
   En la primera versión de `index.html` habíamos escrito nombres combinando guiones y mayúsculas iniciales (por ejemplo `logo-cont`, `#Navegacion`, `footer-p`, `footer-t` y `footer-copy`). Cuando empezamos a darle formato al encabezado y al pie de página notamos que esa mezcla iba a provocarnos errores de dedo en las demás vistas, así que reescribimos todos los selectores en `camelCase` (`logoCont`, `#navegacion`, `footerPrincipal`, `footerEquipo`, `footerCopyright`) antes de crear las páginas secundarias.

2. **Simplificación de la barra de navegación y enlace a Inicio:**  
   Al principio metimos los enlaces del menú dentro de una lista `<ul><li>` y solo habíamos puesto *Menú*, *Galería* y *Promociones* (confiando en que el usuario regresaría al inicio dando clic en el logo). Al aplicar CSS, el `padding` y las viñetas por defecto de la lista desalineaban el centrado del encabezado, y además hacía falta un botón claro para volver a la portada. Quitamos la lista `<ul>`, dejamos los enlaces `<a>` directos controlados con Flexbox (`gap: 25px`) y agregamos el enlace explícito de **Inicio**.

3. **Reorganización de las carpetas de imágenes:**  
   En el primer borrador apuntábamos las imágenes a una sola carpeta general (`imagen/logorestaurante.png`). Al ver cuántas fotos íbamos a necesitar entre platillos, galería y promociones (más de 35 archivos), cambiamos la ruta por `img/` dividida en cuatro subcarpetas (`inicio/`, `menu/`, `galeria/` y `promociones/`) con nombres seriados (`platillo1.png`, `postre1.png`, `galeria1.png`, `promo1.png`, etc.).

4. **Rediseño del pie de página e íconos de redes sociales:**  
   Originalmente el `footer` tenía tres columnas y las redes sociales aparecían únicamente como enlaces de texto (*Instagram*, *Facebook*, *X (Twitter)*). Lo ajustamos a dos bloques principales con `justify-content: space-between` y sustituimos los textos de redes por sus íconos en PNG justo debajo de la dirección del restaurante, logrando que se viera más ordenado.

5. **Transición de `px` a unidades `rem`:**  
   Las primeras pruebas de texto en la sección `#principal` las hicimos con medidas fijas en píxeles (`25px`). Antes de maquetar las secciones de reseñas, tarjetas, FAQ y menú decidimos definir el tamaño base de `10px` en la etiqueta `html` para manejar los demás textos con `rem` y mantener una jerarquía visual consistente entre páginas.

6. **Omisión detectada en el menú (categoría Paquetes y tamaños):**  
   Al revisar con calma las indicaciones del PDF vimos dos puntos que no podíamos pasar por alto en `menu.html`: incluir la subsección de **Paquetes** además de platos principales, postres y bebidas, y especificar en cada producto los tamaños disponibles (**Chico, Mediano y Grande**). Agregamos la cuarta sección `#paquetes` al final del menú e incluimos el desglose de precios por tamaño al pie de cada tarjeta.

7. **Recorte uniforme de fotografías de distinto tamaño:**  
   Como las fotografías descargadas para los platillos, instalaciones y promociones tenían resoluciones y proporciones variadas, en un inicio podían deformarse o descuadrar la altura de las tarjetas. Lo resolvimos aplicando `aspect-ratio: 1 / 1` en las tarjetas cuadradas (menú y galería), `height: 220px` en las tarjetas horizontales (destacados de inicio y promociones) y `object-fit: cover` en todas las imágenes, acompañado de un fondo `#d9d9d9` por si alguna tardaba en cargar.

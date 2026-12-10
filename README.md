# The Bear - Sitio Web y Menú Digital

Proyecto final desarrollado para la materia de **Programación Web 1** por el equipo **Programacacos**.  
Consiste en una página web estática con menú digital para el restaurante **The Bear** (inspirado en el restaurante en River North, Chicago), construida únicamente con HTML5 y CSS3 puro sin utilizar librerías ni frameworks externos.

## Enlaces del proyecto

- **Repositorio en GitHub:** https://github.com/Osii29/ProyectoProgramacionWeb1
- **Sitio publicado (GitHub Pages):** https://osii29.github.io/ProyectoProgramacionWeb1/
- **Documentación del desarrollo:** [docs/documentacion.md](docs/documentacion.md)

## Secciones del sitio

1. **Página principal (`index.html`):** Presentación general del restaurante (*¿Quiénes somos?*), reseñas de críticos y comensales, tarjetas de acceso rápido hacia el resto del sitio y sección de preguntas frecuentes (FAQ).
2. **Menú (`pages/menu.html`):** Catálogo organizado en cuatro categorías (**Platos Fuertes**, **Postres**, **Bebidas** y **Paquetes**). Cada producto incluye fotografía representativa, precio, descripción breve y precios según el tamaño (Chico, Mediano y Grande).
3. **Galería (`pages/galeria.html`):** Mosaico fotográfico con vistas de las instalaciones, platillos de la casa, eventos especiales y trabajo del equipo en cocina.
4. **Promociones (`pages/promociones.html`):** Paquetes familiares, promociones por día de la semana y cupones de descuento divididos en *Comida* y *Postres y Bebidas*.

## Estructura de archivos

```text
ProyectoProgramacionWeb1/
├── index.html               # Página de inicio
├── README.md                # Información general del repositorio
├── css/
│   ├── styles.css           # Estilos globales, encabezado y pie de página
│   ├── inicio.css           # Estilos de la página principal
│   ├── menu.css             # Estilos del menú digital
│   ├── galeria.css          # Estilos de la cuadrícula de galería
│   └── promociones.css      # Estilos de las tarjetas de ofertas
├── docs/
│   ├── documentacion.md     # Diseño previo, maquetado, paleta, tipografía y bitácora de cambios
│   ├── documentacion.pdf    # Versión en PDF de la documentación para entrega
│   └── img/                 # Capturas de los bocetos realizados en wireframe.cc
├── img/
│   ├── inicio/              # Logo, íconos de redes e imágenes de portada
│   ├── menu/                # Fotografías de platillos, postres, bebidas y paquetes
│   ├── galeria/             # Fotografías del restaurante y eventos
│   └── promociones/         # Imágenes de paquetes y ofertas vigentes
└── pages/
    ├── menu.html            # Vista del menú de comida
    ├── galeria.html         # Vista de la galería fotográfica
    └── promociones.html     # Vista de promociones y cupones
```

## Características técnicas

- **HTML5 semántico:** Uso de etiquetas estructurales (`header`, `nav`, `main`, `section`, `article`, `figure`, `blockquote`, `footer`), código comentado por bloques y metadatos SEO en el `<head>` de cada página.
- **CSS3 sin dependencias externas:** Maquetado mediante **CSS Grid** y **Flexbox**, unidades relativas `rem` y adaptación a pantallas de tableta y celular mediante `@media` queries.

## Ejecución local

No requiere instalación de dependencias ni servidor especial:

1. Clonar o descargar este repositorio:
   ```bash
   git clone https://github.com/Osii29/ProyectoProgramacionWeb1.git
   ```
2. Abrir el archivo `index.html` directamente en cualquier navegador web (o mediante la extensión *Live Server* en Visual Studio Code).

---

**Equipo:** Programacacos  
**Materia:** Programación Web 1 — 2026

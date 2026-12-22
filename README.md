# Grupo Scout Abeloura ⚜️

Prototipo web desarrollado para el **Grupo Scout Abeloura**, una asociación enfocada en jóvenes que desean participar en actividades educativas al aire libre y en voluntarios o personas interesadas en realizar donaciones para apoyar al grupo.

Este proyecto ha sido desarrollado para la asignatura de **Desarrollo de aplicaciones web**.

## Autoras

* **África Franco Montero**
* **Isabel Gude Gómez**

---

## Objetivos del Proyecto

* Dar a conocer en qué consiste la asociación, su misión, visión y valores.
* Informar sobre las diferentes actividades que realiza el grupo (rutas, campamentos, reciclaje, plantaciones, excursiones y reuniones).
* Facilitar la participación de jóvenes y voluntarios.
* Proporcionar medios de contacto claros y directos con la asociación.
* Permitir el acceso a documentación relevante (Código Ético) y a la galería de actividades.

---

## Diseño e Identidad Visual

El diseño de la web se basa en una estética cercana, juvenil y vinculada a la naturaleza y los valores del escultismo:

* **Paleta de colores:**
  * Morado principal: `#8f1eae`
  * Lila (fondos): `#f5d0ff`
  * Verde (detalles de naturaleza): `#2e9145`
  * Blanco: `#ffffff`
* **Tipografía:** `League Spartan` (40px para títulos y 17px para párrafos de contenido).

---

## Arquitectura y Mapa de Navegación

La navegación global se mantiene accesible en todas las páginas mediante una cabecera con menú desplegable, buscador y enlace de ayuda:

* **Inicio (`index.html`):** Vista general con resumen de actividades, sección de donaciones, acceso a la galería y barra lateral (`aside`) con contacto.
* **Sobre nosotros (`sobreNosotros.html`):**
  * Quiénes somos
  * Código ético (con opción de descarga)
  * **Coordinadoras (`coordinadoras.html`):** Perfiles del equipo directivo.
* **Qué hacemos (`queHacemos.html`):**
  * **Actividades (`actividades.html`):** Listado detallado de tipos de actividades y carga dinámica de actividades recientes.
  * **Calendario (`calendario.html`):** Programación mensual interactiva.
* **Voluntariados (`voluntariados.html`):**
  * Testimonios de voluntarios.
  * Participar (`participar.html`).
* **Más (`mas.html`):**
  * **Galería (`galeria.html`):** Álbum fotográfico cargado dinámicamente.
  * Contacto (`contactanos.html`).
  * Donaciones (`donaciones.html`).

> **Nota sobre páginas auxiliares:** Las páginas `contactanos.html`, `donaciones.html`, `participar.html` y `ayuda.html` fueron generadas con apoyo de IA únicamente para evitar enlaces vacíos y dar mayor realismo al prototipo, por lo que no forman parte de la funcionalidad principal evaluable.

---

## Tecnologías y Técnicas Implementadas

### 1. HTML5 Semántico
Estructuración completa mediante etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<table>`).

### 2. CSS3 y Diseño Responsivo
Se han aplicado **5 técnicas distintas de maquetación responsiva** en las páginas principales:

| Página | Técnica Responsiva | Descripción |
| :--- | :--- | :--- |
| `index.html` | **Flexible Grids con `float`** | Columna principal al 70% (`float: left`) y barra lateral al 30% (`float: right`) en pantallas `>= 992px`. |
| `voluntariados.html` | **CSS Multicol** | Testimonios divididos en 3, 2 o 1 columna según el ancho de pantalla mediante `column-count`. |
| `coordinadoras.html` | **Flex Container (Flexbox)** | Tarjetas de las coordinadoras alineadas en fila (`row`) en escritorio y en columna (`column`) en móvil. |
| `sobreNosotros.html` | **CSS Grid** | Distribución en cuadrícula (`3fr 1fr`) para organizar las secciones principales y el acceso a coordinadoras. |
| `actividades.html` | **Bootstrap** | Sistema de rejilla (`container`, `row`, `col-md-4`) para mostrar 6 actividades en 2 filas de 3 columnas. |

### 3. JavaScript (DOM, ES6, jQuery y AJAX)

* **Acceso y manipulación del DOM:**
  * **Efecto en `coordinadoras.html`:** Al pasar el ratón (`mouseover`/`mouseout`) sobre la tarjeta de una coordinadora, se crea y muestra dinámicamente un `<span>` con su cargo (*Presidenta* / *Vicepresidenta*) y se resalta el fondo.
  * **Efecto en `calendario.html`:** Al hacer clic (`click`) en cualquier día del calendario, la celda se resalta con la clase `.seleccionado` y se muestra un panel lateral con las actividades programadas para ese día.
* **JavaScript ES6:**
  * **Botón "Subir" en `index.html`:** Detecta el evento `scroll` (`window.scrollY > 200`) usando funciones flecha y muestra un botón que permite volver arriba suavemente con `window.scrollTo({ top: 0, behavior: "smooth" })`.
* **jQuery:**
  * **Desplegables en `voluntariados.html`:** Los testimonios se ocultan inicialmente con `.hide()` y se despliegan/ocultan de forma animada mediante `.slideToggle(400)` al hacer clic en el nombre del voluntario, rotando el icono de flecha.
* **Carga dinámica de datos (AJAX / Fetch):**
  * **XML en `galeria.html`:** Carga automática de imágenes desde `datos/galeria.xml` utilizando `XMLHttpRequest` y `DOMParser`.
  * **JSON en `actividades.html`:** Carga bajo demanda (al pulsar el botón *"Cargar actividades"*) de las actividades recientes desde `datos/actividades.json` usando `fetch()` y promesas.

---

## Estructura del Proyecto

```text
AbelouraWeb/
├── index.html
├── datos/
│   ├── actividades.json
│   └── galeria.xml
├── diseño/
│   ├── calendario.css
│   ├── coordinadoras.css
│   ├── donaciones.css
│   ├── galeria.css
│   ├── general.css
│   ├── index.css
│   ├── mas.css
│   ├── participar.css
│   ├── queHacemos.css
│   ├── sobreNosotros.css
│   └── voluntariados.css
├── imagenes/
│   ├── actividades.avif
│   ├── aside.avif
│   ├── calendario.png
│   ├── campamento.avif
│   ├── codigoEtico.avif
│   ├── coordinadoraA.avif
│   ├── coordinadoraI.avif
│   ├── excursion.avif
│   ├── f[1-23].avif        # Imágenes de la galería (1 a 23)
│   ├── florLis.png
│   ├── gmail.avif
│   ├── hormiga.png
│   ├── logoGrupo.avif
│   ├── lupa.png
│   ├── ninosdibujo.png
│   ├── plantacion.avif
│   ├── quienesSomos.avif
│   ├── reciclaje.avif
│   ├── rrss.avif
│   ├── rutas.avif
│   ├── sandwich.avif
│   ├── separador-peque.png
│   ├── separador.png
│   ├── tlfno.avif
│   └── ubi.avif
└── paginas/
    ├── actividades.html
    ├── ayuda.html
    ├── calendario.html
    ├── contactanos.html
    ├── coordinadoras.html
    ├── donaciones.html
    ├── galeria.html
    ├── mas.html
    ├── pagCargando.html
    ├── participar.html
    ├── queHacemos.html
    ├── sobreNosotros.html
    └── voluntariados.html
```

---

## Cómo ejecutar el proyecto

Debido a que la galería (`galeria.xml`) y las actividades recientes (`actividades.json`) utilizan peticiones asíncronas (`XMLHttpRequest` y `fetch`), se recomienda abrir el proyecto a través de un servidor local para evitar bloqueos de CORS en el navegador:

1. Clona o descarga este repositorio.
2. Abre la carpeta `AbelouraWeb/` en **Visual Studio Code**.
3. Inicia el servidor con la extensión **Live Server** (clic derecho en `index.html` → *Open with Live Server*).
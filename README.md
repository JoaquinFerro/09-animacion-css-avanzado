# Viajes — Animaciones CSS y Diseño Responsivo

Catálogo de destinos turísticos (España, Colombia y Venecia) desarrollado como ejercicio del Módulo de CSS Avanzado (Animaciones) de mi formación en Desarrollo Web Front-End con Desafío Latam.

Este proyecto es la novena pieza de mi portafolio, después de `01-curriculum-futbolista` (HTML básico), `02-curriculum-vitae-jferro` (Bootstrap 5), `03-pizzeria-ramos` (CSS), `04-flexbox-iguana` (Flexbox), `05-bootstrap-cuppon` (Bootstrap 5), `06-flexbox-chat` (Flexbox), `07-css-grid-ecommerce` (CSS Grid) y `08-css-media-queries` (Media Queries). Aquí profundicé en las animaciones fluidas, el rendimiento y el diseño de grillas dinámicas.

---

## 🎯 Objetivo

Practicar el uso de animaciones CSS y maquetación avanzada en un sitio multipágina:

* Creación de un carrusel de imágenes automático usando `@keyframes` y `transform`
* Optimización de animaciones para que sean procesadas por la GPU
* Aplicación de efectos 3D (hover) en las tarjetas de la galería
* Uso de CSS Grid inteligente (`auto-fit` y `minmax`) para una galería responsive
* Implementación de buenas prácticas de accesibilidad visual

---

## 🛠️ Tecnologías usadas

* **HTML5** — estructura semántica y múltiples páginas
* **CSS3** — estilos, transiciones, animaciones y diseño
* **CSS Grid** — layout principal y galería de imágenes dinámica
* **Flexbox** — alineación de menús, carrusel y footer
* **CSS Animations** — uso de `@keyframes`, `translateX`, `translateY` y `box-shadow`
* **Font Awesome** — iconografía de redes sociales
* **Accesibilidad CSS** — `@media (prefers-reduced-motion)`

---

## 📁 Estructura del proyecto

```text
09-animacion-css-avanzado/
├── index.html
├── colombia.html
├── venecia.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css       ← estilos, animaciones y grid
    └── images/
        └── imágenes de los destinos turísticos

```        

## 🎨 Secciones del sitio

1. **Header (Carrusel)**
   * Slider automático de 4 imágenes por página
   * Animación infinita controlada por `@keyframes` con transiciones suaves (ease-in-out)

2. **Menu (Navegación)**
   * Logo de la marca "GJ"
   * Enlaces a las 3 páginas (España, Colombia, Venecia)
   * Adaptación de menú horizontal (móvil) a vertical lateral (escritorio)

3. **Main — Galería**
   * Grilla inteligente de 8 imágenes por destino
   * Tarjetas con efecto hover 3D (elevación y sombra)
   * Textos descriptivos alineados uniformemente

4. **Footer (Inferior)**
   * Redes sociales con iconos, atributos `aria-label` y seguridad (`rel="noopener noreferrer"`)
   * Copyright

---

## 🧠 Aprendizajes

* **Optimización de animaciones:**
   * Entender la diferencia entre animar `margin` (que causa reflow y consume CPU) vs animar `transform` (acelerado por la GPU).
   * Uso de `will-change: transform` para mejorar el rendimiento.
   * Matemáticas del carrusel: manejo de porcentajes (`width: 400%` y `translateX(-25%)`) para mover exactamente una imagen a la vez.

* **Efectos visuales avanzados:**
   * Creación de sombras dinámicas (`box-shadow`) y elevación (`translateY`) en estados `:hover`.
   * Uso de `object-fit: cover` para garantizar simetría visual en imágenes con distintas proporciones sin deformarlas.

* **CSS Grid Moderno:**
   * Implementación de `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` para eliminar la necesidad de Media Queries en la galería.

* **Accesibilidad y Buenas Prácticas:**
   * Implementación de `@media (prefers-reduced-motion: reduce)` para usuarios con sensibilidad al movimiento (vértigo o migrañas).
   * Limpieza de etiquetas obsoletas (reemplazo de `<center>` por clases CSS).
   * Uso de `aria-label` en enlaces que solo contienen iconos.

---

## 📅 Línea de tiempo

* 2024 — Ejercicio original del Módulo de CSS Avanzado (Animaciones) en Desafío Latam
* Diciembre 2026 — Revisión profunda, optimización del carrusel y corrección de errores de responsive
* Diciembre 2026 — Publicado en GitHub como pieza de portafolio

---

## 👤 Autor

**Joaquín Ferro Vasco**

* 🎨 Diseñador Gráfico | Desarrollador Front-End en formación
* 📧 [joaquin.ferro@gmail.com](mailto:joaquin.ferro@gmail.com)
* 🐙 [GitHub](https://github.com/JoaquinFerro)
* 💼 [LinkedIn](https://www.linkedin.com/in/tu-perfil)
* 🌐 [Portafolio personal](https://tu-portafolio.com)

---

*Este proyecto forma parte de mi proceso de aprendizaje en desarrollo front-end. Agradezco cualquier comentario o sugerencia.*
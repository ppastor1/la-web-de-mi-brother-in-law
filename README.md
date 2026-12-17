# La web de mi brother-in-law

**Persianas Paco** instala y repara persianas, toldos y mosquiteras. [Visitar la web publicada](https://la-web-de-mi-brother-in-law.vercel.app/).

## Abrir la web en local

Descarga y descomprime el repositorio o clona tu fork. Abre `index.html` en el navegador y usa el menú para recorrer el sitio. No hace falta instalar nada ni compilar.

- [Inicio](index.html) presenta los servicios, explica cómo trabajamos e incluye el formulario de contacto.
- [Productos](productos.html) muestra el catálogo y permite filtrar por categoría.
- [Blog](blog.html) reúne consejos y artículos con un índice de enlaces.

Las tres páginas HTML comparten `styles.css` y `script.js`. El JavaScript existente gestiona, entre otras cosas, el filtro y el formulario. Si un encargo se limita a HTML y CSS, conserva ese comportamiento sin añadir JavaScript, frameworks ni consultas de medios (`@media`).

## Contacto y pruebas

El formulario comprueba que **nombre** y **mensaje** tengan contenido después de quitar los espacios de los extremos. Si faltan, muestra un aviso bajo cada campo vacío y enfoca el primero. El servicio se toma del desplegable sin validación adicional.

Con ambos campos completos, se abre WhatsApp con el nombre, el servicio y el mensaje preparados. El usuario decide si los envía. Los datos de contacto son de ejemplo. Para probar los avisos, deja los campos vacíos y pulsa el botón del formulario. No envíes mensajes de prueba a terceros.

## Antes de publicar

1. Sustituye el valor de `TELEFONO` al principio de `script.js` (línea 6, debajo de los comentarios). Usa el prefijo del país y solo dígitos, sin espacios ni `+`. Así se actualizan el número visible y los enlaces de llamada y WhatsApp.
2. Confirma con Paco qué productos están en stock y cuáles se sirven bajo pedido en `productos.html`.

# Asistencia Nancy • Plan Hogar (PWA)

Aplicación web progresiva (PWA) ligera y *offline-first* diseñada para facilitar el acceso rápido a emergencias médicas, agendamiento de prestaciones y llamadas familiares.

## Archivos incluidos
- `index.html`: Interfaz principal y navegación entre pantallas.
- `datos_plan.json`: Datos editables de teléfonos, servicios y copagos.
- `manifest.json`: Configuración de instalación en pantalla de inicio.
- `sw.js`: Service Worker para funcionamiento sin conexión.
- `icon.svg`: Ícono de la aplicación.

## Cómo probar en Android antes de subir
1. Extrae los archivos en una carpeta de tu teléfono.
2. Puedes abrir `index.html` directamente en Chrome (incluye respaldo interno para funcionar incluso sin servidor local) o levantar un servidor rápido con `python -m http.server 8000`.

## Cómo publicar en GitHub Pages
1. Crea un repositorio en GitHub (por ejemplo `asistencia-nancy`) y sube los 5 archivos a la raíz (`main`).
2. Ve a **Settings → Pages**, selecciona la rama `main` y carpeta `/ (root)` y guarda.
3. Abre la URL generada en Chrome en el teléfono de Nancy y selecciona **Agregar a la pantalla principal**.

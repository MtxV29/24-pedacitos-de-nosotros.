# 24 pedacitos de nosotros

Calendario de Adviento romántico de 24 puertas. Está hecho con HTML, CSS y JavaScript vanilla: no usa backend ni base de datos.

## Archivos
- `index.html`: estructura de la página.
- `style.css`: diseño responsive, animaciones y estilos.
- `app.js`: editor, guardado local, calendario de destinatario, grabación de audio y enlaces compartibles.
- `.nojekyll`: evita que GitHub Pages procese el sitio con Jekyll.

## Probar en tu computador
1. Descarga y descomprime la carpeta.
2. Abre `index.html` en un navegador moderno.
3. Completa los nombres y el mensaje de portada.
4. Toca cada puerta para editarla y pulsa **Guardar sorpresa**.
5. Pulsa **Generar mi link**, luego **Copiar link** o **Compartir por WhatsApp**.
6. Abre el enlace generado para comprobar la vista de destinatario.

> La grabación de voz requiere permiso de micrófono y funciona en contextos seguros (HTTPS o localhost). Si abres el archivo directamente y el navegador bloquea el micrófono, puedes subir un archivo de audio.

## Publicar gratis en GitHub Pages
1. Entra a [GitHub](https://github.com/) e inicia sesión.
2. Crea un repositorio nuevo, por ejemplo `24-pedacitos-de-nosotros`.
3. Sube `index.html`, `style.css`, `app.js`, `README.md` y `.nojekyll` a la raíz del repositorio.
4. En el repositorio, abre **Settings → Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**.
6. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
7. Espera unos minutos. GitHub mostrará la dirección pública del sitio en esa misma sección.
8. Abre esa dirección y crea tu calendario. El enlace que genera la web ya incluye los datos.

## Cómo se guardan y comparten los datos
- El borrador del creador se guarda en `localStorage` del navegador y dispositivo donde lo editas.
- El botón de generar enlace serializa el calendario, lo comprime con gzip cuando el navegador lo permite y lo codifica en el fragmento `#cal=...` de la URL.
- El destinatario no necesita iniciar sesión ni tener acceso a tu almacenamiento local.
- No existe sincronización entre dispositivos: para continuar editando en otro navegador, conserva una copia del enlace generado y ábrela en ese navegador. El almacenamiento local se actualiza mientras editas.

## Recomendaciones importantes
- **Haz una copia del enlace final.** Si borras los datos del navegador, el borrador local puede perderse.
- Las fotos, audios y vídeos se incrustan en el enlace como datos. Archivos grandes pueden producir enlaces muy extensos, y algunos servicios de mensajería o navegadores pueden truncarlos. Usa imágenes optimizadas y vídeos cortos/comprimidos; para vídeos grandes es mejor pegar un enlace de YouTube.
- El vídeo de YouTube se reproduce incrustado. Los enlaces de Spotify y YouTube de canciones se abren en una pestaña nueva.
- Las puertas se desbloquean según el día del mes de diciembre del dispositivo del destinatario. El Modo Demo permite desbloquear las 24 puertas para probar la vista.
- La portada y el contenido son visibles para cualquier persona que tenga el enlace. No incluyas información privada.
- Google Fonts necesita conexión a internet para cargar las tipografías; si no hay conexión, se usan fuentes de respaldo.

## Compatibilidad
Se recomienda una versión reciente de Chrome, Edge, Firefox o Safari. Para grabar audio se necesita HTTPS o localhost y permiso de micrófono.

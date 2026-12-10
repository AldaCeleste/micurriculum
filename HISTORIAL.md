# Historial — Clase06_Ejercicio29

## Tarea 01 — Clonar el repositorio y configurar Git
**Fecha:** 2026-12-08
**Pedido:** clonar `https://github.com/AldaCeleste/micurriculum.git` en `C:\IAGenerativa\Clase06_Ejercicio29` y configurar Git con el usuario `Alda Celeste` y el correo `aceleste.paez46@gmail.com`.
**Qué se hizo:** se clonó el repositorio, se guardaron `user.name=Alda Celeste` y `user.email=aceleste.paez46@gmail.com` en la configuración local `.git/config`, y se verificó que Git reconoce la rama `main`, vinculada a `origin/main`. Para operar con Git en este entorno hubo que marcar la ruta como segura debido a la diferencia de propietario entre Windows y el usuario del sandbox.
**Qué falta:** Nada.

## Tarea 02 — Instrucciones para guardar y sincronizar cambios
**Fecha:** 2026-12-08
**Pedido:** guardar en el `AGENTS.md` del repositorio qué operaciones realizar cuando el usuario diga «subí los cambios», «bajá los cambios» o «guardá una versión», siempre en este repositorio.
**Qué se hizo:** se creó `AGENTS.md` con esas reglas: commit descriptivo seguido de push para «subí los cambios», `git pull` para «bajá los cambios» y solo commit descriptivo para «guardá una versión». También se indicó mantener actualizado el historial y el README, y se agregó un resumen a `README.md`.
**Qué falta:** Nada.
## Tarea 03 — Publicar los cambios del repositorio
**Fecha:** 2026-12-08
**Pedido:** subir los cambios al repositorio remoto.
**Qué se hizo:** se creó el commit `88c2081` (`Document repository workflow and add curriculum`) con `AGENTS.md`, `README.md`, `HISTORIAL.md` y `mi curriculum.txt`. El reintento de `git push origin main` respondió `Everything up-to-date`, y `git status` confirmó `main` sincronizada con `origin/main`.
**Qué falta:** Nada.
## Tarea 04 — Reintentar y verificar el push
**Fecha:** 2026-12-08
**Pedido:** reintentar la publicación de los cambios.
**Qué se hizo:** git push origin main respondió Everything up-to-date; git status --short --branch mostró ## main...origin/main. Se confirmó que el commit anterior ya está publicado y que no quedan cambios pendientes.
**Qué falta:** Nada.

## Tarea 05 — Crear documento con datos personales
**Fecha:** 2026-12-08
**Pedido:** crear un archivo Word en esta carpeta con los datos nuevos de Alda Celeste.
**Qué se hizo:** se creó `Datos_Alda_Celeste.docx` con nombre `Alda Celeste` y correo `aceleste.paez46@gmail.com`, sin agregar otros datos.
**Qué falta:** Nada.

## Tarea 06 — Pasar el currículum del PDF a Word
**Fecha:** 2026-12-09
**Pedido:** copiar el contenido de `CV Alda Celeste Paez - Catamarca 2.pdf` desde Descargas a un documento Word, sin la foto ni los datos del DNI.
**Qué se hizo:** se extrajo el texto de las 2 páginas del PDF y se creó `Curriculum_Alda_Celeste.docx` con las secciones de perfil, experiencia laboral, estudios, idiomas, computación y datos de interés. No se trasladaron imágenes ni datos del DNI. `Datos_Alda_Celeste.docx` estaba bloqueado por Word (archivo temporal de bloqueo presente), por lo que se conservó intacto y se guardó el CV en un archivo nuevo de esta carpeta.
**Qué falta:** si se requiere que el contenido quede específicamente dentro de `Datos_Alda_Celeste.docx`, cerrar ese documento en Word y volver a solicitar la actualización.

## Tarea 07 — Publicar el currículum en GitHub
**Fecha:** 2026-12-09
**Pedido:** subir el archivo Word del CV al repositorio de GitHub `mi curriculum`.
**Qué se hizo:** se publicó el commit `3ff57c5` (`Add Alda Celeste curriculum`) con el Word, este historial y el README en `origin/main`. `git status` confirmó que la rama quedó sincronizada.
**Qué falta:** Nada.

## Tarea 08 — Crear una página web para mostrar el currículum
**Fecha:** 2026-12-10
**Pedido:** crear una primera página web pequeña para visualizar el currículum.
**Qué se hizo:** se creó `index.html`, una página adaptable a celular y computadora con perfil, experiencia, estudios, idiomas, herramientas y medios de contacto. No incluye foto ni DNI.
**Qué falta:** Nada.

## Tarea 09 — Subir la página web a GitHub
**Fecha:** 2026-12-10
**Pedido:** subir los cambios al repositorio en la nube de GitHub.
**Qué se hizo:** se publicó el commit `3fb1920` (`Add responsive curriculum webpage`) con `index.html`, el historial y el README en `origin/main`.
**Qué falta:** Nada.

## Tarea 10 — Agregar menú y opción para guardar el CV en PDF
**Fecha:** 2026-12-10
**Pedido:** agregar un menú hamburguesa y un botón para descargar el currículum en PDF.
**Qué se hizo:** se agregó navegación desplegable con enlaces a las secciones y un botón que abre el diálogo de impresión del navegador; desde allí se puede elegir “Guardar como PDF”. Se ocultaron los controles al imprimir. Word COM no pudo iniciarse en esta sesión (error 80070520), por eso el PDF se guarda desde el navegador.
**Qué falta:** Nada.

## Tarea 11 — Publicar las mejoras de navegación y PDF
**Fecha:** 2026-12-10
**Pedido:** incorporar al sitio un menú hamburguesa y la opción de guardar el currículum como PDF.
**Qué se hizo:** se publicó el commit `0013dcc` (`Add navigation and PDF print option`) con los cambios de `index.html`, el historial y el README en `origin/main`.
**Qué falta:** Nada.

## Tarea 12 — Profesionalizar el diseño de la página
**Fecha:** 2026-12-10
**Pedido:** mejorar la presentación visual de la página del currículum.
**Qué se hizo:** se refinó la paleta y la jerarquía visual, se destacó el resumen profesional, se reorganizaron las tarjetas y la experiencia en una línea de tiempo, y se ajustaron las vistas para celular e impresión. Se conservaron el menú y el botón de PDF. El push de la actualización no pudo conectarse con `github.com:443`.
**Qué falta:** publicar la actualización en `origin/main` cuando haya conexión con GitHub.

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
**Qué se hizo:** se creó el commit local `4a8a9d3` (`Document repository workflow and add curriculum`) con `AGENTS.md`, `README.md`, `HISTORIAL.md` y `mi curriculum.txt`. El intento de `git push origin main` no pudo autenticarse: Git indicó que no podía solicitar usuario/contraseña de forma interactiva. No se confirmó la publicación en GitHub.
**Qué falta:** iniciar sesión o configurar credenciales de GitHub en Windows y repetir `git push`.

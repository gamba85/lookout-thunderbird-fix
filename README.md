# lookout-thunderbird-fix
LookOut Fix for Thunderbird (Up to 163.*)

# LookOut Fix para Thunderbird (Hasta versión 163.*)

Versión modificada de LookOut (fix version) 7.4.1 para que funcione con
Thunderbird 162, mientras el creador publica la actualización oficial en
[addons.thunderbird.net](https://addons.thunderbird.net/en-US/thunderbird/addon/lookout-fix-version/).

## ¿Por qué se creó esta versión?
La extensión oficial de LookOut deja de ser compatible cuando Thunderbird
actualiza a una versión nueva, porque su manifiesto impone un límite estricto
de versión máxima (`strict_max_version`) y el creador tarda unos días en
publicar la versión actualizada. Mientras tanto, Thunderbird desactiva el
complemento y no se pueden decodificar los archivos adjuntos
`Winmail.dat` / `TNEF`.

Esta versión corregida mantiene el complemento funcionando durante esa
espera.

---

## ¿Cómo se ha modificado?
Sin alterar las funciones de la extensión, solo se toca la compatibilidad:

1. **Corrección del manifiesto (`manifest.json`):**
   * Se extrajo el contenido del paquete oficial 7.4.1 y se editó
     `manifest.json`.
   * Se actualizó `strict_max_version` a `"163.*"` dentro de la
     configuración de Gecko (compatible desde Thunderbird 140.0 hasta
     163.*), eliminando el bloqueo que impedía usarlo en Thunderbird 162.
   * El resto de archivos es idéntico al paquete anterior.

2. **ID y nombre de la extensión:**
   * El ID interno del complemento es `lookout@s3_fix_version`.
   * El archivo final se llama `lookout@s3_fix_version.xpi`, para facilitar
     su despliegue automatizado (vía carpeta de sistema
     `distribution/extensions` o inyección en perfil de usuario).

3. **Reempaquetado:**
   * Se volvió a comprimir la estructura actualizada en un archivo `.xpi`
     limpio, probado en Thunderbird 162 tanto para instalación manual como
     para despliegue por script en entornos corporativos.

---

## Guía de Instalación
1. Descarga el archivo `lookout@s3_fix_version.xpi` adjunto en la sección
   **Assets** de la última release.
2. Abre Thunderbird y ve a **Complementos y temas** (`Ctrl + Mayús + A`).
3. Haz clic en el icono de la rueda dentada ⚙️ arriba a la derecha y
   selecciona **Instalar complemento desde archivo...**
4. Selecciona el archivo `.xpi` descargado y confirma la instalación.

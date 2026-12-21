---
layout: page
title: Soporte
permalink: /soporte
---

¿Tienes una duda, un problema o una sugerencia? Escríbenos a **{{ site.contact_email }}**. Te responderemos lo antes
posible.

Para ayudarte mejor, indica el dispositivo y la versión del sistema (por ejemplo, «Mac con macOS 26», «iPhone con
iOS 26» o «PC con Windows 11»), la versión de NexoCMD (Ajustes) y qué ocurre. **No envíes nunca contraseñas ni claves privadas.**

## Preguntas frecuentes

**¿Dónde se guardan mis contraseñas?**
En Mac, iPhone e iPad, en el llavero de tu dispositivo; en Windows, en el Administrador de credenciales. NexoCMD no tiene
servidores propios: solo se usan para entrar en los servidores a los que te conectas. En Mac, iPhone e iPad puedes elegir
guardarlas en el llavero de iCloud, que Apple cifra de extremo a extremo.

**El panel de archivos no sigue mis `cd`.**
Funciona con bash y zsh. Comprueba que el icono de cadena del panel está activado y que la opción está activa en la
conexión. Otros shells (fish, csh…) aún no se admiten.

**La barra de estado no aparece.**
Solo está disponible en servidores Linux, porque lee la información de `/proc`.

**Me sale un aviso rojo de que la clave del servidor ha cambiado.**
Si has reinstalado el servidor, es normal: olvida el servidor en **Servidores de confianza** y vuelve a conectar.
Si no esperabas el cambio, no continúes.

**¿Puedo sincronizar mis conexiones entre dispositivos?**
Sí, y es opcional. Entre Mac, iPhone e iPad: activa **Sincronizar con iCloud** en Ajustes. Para incluir también
Windows: en Ajustes, **Sincronizar con otros equipos** → **Activar…**, y elige una carpeta que vean todos (OneDrive,
iCloud Drive, Dropbox o un disco de red). Va cifrada de extremo a extremo; para añadir otro equipo escribes en él el
código de recuperación que te enseña el primero. Las contraseñas y claves privadas solo viajan si activas **Incluir
contraseñas y claves privadas** en cada equipo (apagado de serie; también van cifradas).

## Manual

Consulta el [manual de uso](manual).

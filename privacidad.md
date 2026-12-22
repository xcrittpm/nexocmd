---
layout: page
title: Privacidad
permalink: /privacidad
---

_Última actualización: 22 de diciembre de 2026_

NexoCMD está diseñada para que tus datos sean solo tuyos. Esta política se aplica a NexoCMD para Mac, iPhone, iPad
y Windows.

## Datos que recogemos

**Ninguno.** NexoCMD no recoge, no almacena en servidores propios, no vende ni comparte datos personales ni de uso.
No incluye analíticas, publicidad, rastreo ni herramientas de terceros que lo hagan. No necesitas crear ninguna
cuenta.

## Datos que guarda la app en tu dispositivo

- **Conexiones y ajustes** (nombres, servidores, usuarios, carpetas, etiquetas, notas, servidores de confianza): en
  el almacenamiento de la app en tu dispositivo.
- **Contraseñas, claves privadas y frases de paso**: en el llavero (Keychain) de tu dispositivo, cifradas por el
  sistema. No se incluyen en las exportaciones.

**En Windows**, las conexiones y los ajustes se guardan en la carpeta de datos de la app de tu usuario, y
las contraseñas, claves privadas y frases de paso, cifradas por el sistema y solo en ese equipo: hasta la versión 1.5.2, en
el **Administrador de credenciales de Windows**; desde la 1.5.3, en un **archivo cifrado por Windows para tu usuario**,
junto a los datos de la app.

Estos datos no salen de tu dispositivo salvo que tú los exportes o actives una sincronización (con iCloud o por carpeta).

## Sincronización con iCloud (opcional)

Si la activas en Ajustes, tus conexiones, carpetas y servidores de confianza se guardan en la **base de datos privada
de tu propia cuenta de iCloud**, para tenerlos en tu Mac, iPhone e iPad. Se guardan **cifrados de extremo a
extremo**: solo tus dispositivos pueden leerlos; ni Apple ni nosotros tenemos acceso. Nosotros no tenemos ningún
servidor y no recibimos esos datos.

Las contraseñas, claves privadas y frases de paso **no se sincronizan** salvo que actives también la opción de
guardarlas en el **llavero de iCloud**, que Apple cifra de extremo a extremo y sincroniza entre tus dispositivos.

Las carpetas que marques como «solo en este dispositivo» no se sincronizan. Puedes desactivar la sincronización en
cualquier momento, y borrar los datos de NexoCMD de iCloud desde los ajustes de iCloud de tu dispositivo.

## Sincronización con otros equipos por carpeta (opcional)

Para juntar tu biblioteca entre Windows, Mac, iPhone e iPad, puedes elegir en Ajustes una **carpeta tuya**: una
carpeta de OneDrive, iCloud Drive, Dropbox, un disco de red o un NAS. Cada equipo deja en ella un archivo **cifrado
de extremo a extremo** (AES-256-GCM) con tus conexiones, carpetas, credenciales (sin sus contraseñas), plantillas,
comandos guardados y, si lo eliges, los servidores de confianza. La clave se crea en tu equipo, se guarda solo en su
llavero o en su Administrador de credenciales y no sale de él: para añadir otro equipo escribes tú el código de
recuperación. Nosotros no tenemos ningún servidor y no recibimos esos datos.

Las contraseñas, claves privadas y frases de paso **no van a la carpeta** salvo que actives **Incluir contraseñas y
claves privadas** en cada equipo (viene apagado y pide identificarte). Entonces viajan dentro del mismo archivo cifrado
de extremo a extremo, solo entre los equipos que también lo tienen activado; quien tenga el código de recuperación
podría leerlas. Puedes apagarlo cuando quieras (las ya copiadas siguen en los otros equipos). El servicio donde está la carpeta guarda
los archivos cifrados y no puede leerlos; sí puede ver que usas NexoCMD, cuántos equipos la usan, el tamaño de cada
archivo y cuándo cambia. Puedes dejar de sincronizar en cualquier momento y borrar la carpeta cuando quieras.

## Conexiones de red

La app solo se conecta a los servidores que tú configuras, para las funciones que tú usas (terminal, archivos,
túneles, estado del servidor, escritorio remoto), y a las direcciones que escribes en las herramientas de red. Esas
comunicaciones van directamente de tu dispositivo a su destino, sin pasar por ningún servidor nuestro, y cifradas salvo
que uses un protocolo que no cifra, como Telnet o FTP sin TLS.

La barra de estado ejecuta en tu servidor comandos de **solo lectura** para mostrar CPU, memoria, disco y red; esa
información se muestra en pantalla y no se guarda ni se envía a nadie.

**Aviso de versiones nuevas:** al abrirse, la app pregunta a la App Store (en Mac, iPhone y iPad) o a la Microsoft
Store (en Windows) si hay una versión más reciente. La consulta solo lleva el identificador público de la app, ningún
dato tuyo, y no pasa por ningún servidor nuestro. En Mac, iPhone e iPad, hasta la
versión 1.4, puedes desactivarla en Ajustes («Avisar de versiones nuevas al abrir»).

## Portapapeles

En las sesiones de escritorio remoto, si tienes activado «Compartir portapapeles», el texto y los archivos que
copias se comparten entre tu dispositivo y el equipo remoto al que estás conectado. No pasa por ningún servidor nuestro.

En el terminal, la app solo lee el portapapeles cuando tú pegas, y solo escribe en él cuando copias (o seleccionas
texto, si tienes activado «Copiar al seleccionar»).

## Permisos

- **Archivos**: solo los que eliges para subir o importar (por ejemplo, una exportación de otra app de conexiones), y la carpeta Descargas en Mac para guardar descargas, capturas de pantalla y el texto del terminal.
- **Archivos en Windows**: solo los que eliges para importar una clave o la biblioteca, y dónde guardar una
  exportación.
- **Fotos** (iPhone y iPad): solo para **añadir** una captura de pantalla cuando tú eliges guardarla ahí. La app no
  lee tu fototeca.
- **iCloud**: solo si activas la sincronización.
- **Carpeta de la sincronización**: solo la que eliges para sincronizar con otros equipos.
- **Red**: para conectar con tus servidores.

## Menores

La app es una herramienta profesional y no está dirigida a menores.

## Cambios

Si esta política cambia, publicaremos la nueva versión en esta página con su fecha.

## Contacto

Para cualquier pregunta sobre privacidad: **{{ site.contact_email }}**.

[English version](en/privacy)

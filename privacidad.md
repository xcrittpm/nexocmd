---
layout: page
title: Privacidad
permalink: /privacidad
---

*[English version](en/privacy)*

_Última actualización: 24 de diciembre de 2026_

Esta política se aplica a NexoCMD para Mac, iPhone, iPad y Windows.

**En resumen:** la app es gratis, sin anuncios ni compras. No recoge datos tuyos y no tenemos servidores. Lo que guardas
se queda en tus dispositivos, salvo lo que se sincroniza (en Mac, iPhone e iPad, iCloud viene activado) y lo que tú
exportes o guardes en otro sitio.

## Responsable

NexoCMD la hace una sola persona, **Borja Gonzalez Cora** (España), por afición, en su tiempo libre y sin ganar dinero con ella. Es
quien responde de esta política; cuando aquí pone «nosotros», es esa persona. Contacto: **{{ site.contact_email }}**.

## Datos que recogemos

**La app no recoge ninguno.** NexoCMD no recoge, no almacena en servidores propios, no vende ni comparte datos
personales ni de uso. No incluye analíticas, publicidad, rastreo ni herramientas de terceros que lo hagan. No necesitas
crear ninguna cuenta. Los únicos datos personales que tratamos son los de los correos que tú nos envías (ver «Correos
que nos envías»).

Apple y Microsoft pueden darnos estadísticas de descargas e informes de cierres de la app, según sus propias políticas y
la configuración de tu dispositivo. Los recogen ellos, no la app, y no nos dicen quién eres.

Esta web está alojada en GitHub Pages. No usa cookies ni analíticas nuestras, pero GitHub puede registrar tu dirección
IP cuando la visitas, según su [declaración de
privacidad](https://docs.github.com/es/site-policy/privacy-policies/github-general-privacy-statement).

## Correos que nos envías

Si nos escribes, usamos tu dirección y lo que nos cuentes **solo para responderte** y resolver tu consulta. La base
legal es nuestro interés legítimo en atender a quien nos escribe. El buzón es de iCloud, así que Apple guarda los
mensajes como proveedor del correo. No los usamos para publicidad ni se los damos a nadie más, salvo obligación legal.
Los borramos como máximo **12 meses** después del último mensaje.

Puedes pedirnos acceder a esos datos, corregirlos, borrarlos, limitar su uso u oponerte a él, escribiendo a la misma
dirección. Si crees que no los tratamos bien, puedes reclamar ante la [Agencia Española de Protección de
Datos](https://www.aepd.es) o ante la autoridad de tu país.

## Datos que guarda la app en tu dispositivo

- **Conexiones y ajustes** (nombres, servidores, usuarios, carpetas, etiquetas, notas, plantillas, comandos guardados,
  credenciales sin su contraseña, servidores de confianza y fecha de la última conexión): en el almacenamiento de la app
  en tu dispositivo.
- **Contraseñas, claves privadas y frases de paso**: en el llavero (Keychain) de tu dispositivo, cifradas por el
  sistema. No se incluyen en las exportaciones.
- **Último estado del servidor**: con cada conexión SSH a un servidor Linux que tenga activado el panel de archivos
  (SFTP), un resumen de esa visita (fechas, uso de CPU, memoria y disco, carga y tiempo encendido) para enseñártelo en
  su ficha. De serie se guarda solo la última; si activas el historial, las 20 últimas. Si activas «Avisar de lo que ha
  cambiado desde tu última visita», también los servicios caídos y las actualizaciones pendientes. Lo que tiene más de
  90 días se borra la siguiente vez que se guarda algo de esa conexión. No se incluye en las exportaciones. Puedes
  apagarlo en Ajustes o en cada conexión. Apagarlo no borra lo que ya esté en iCloud: usa antes «Borrar el historial…».

**En Windows**, las conexiones y los ajustes se guardan en la carpeta de datos de la app de tu usuario, y las
contraseñas, claves privadas y frases de paso, cifradas por el sistema y, salvo que actives incluirlas en la
sincronización por carpeta, solo en ese equipo: hasta la versión 1.5.2, en el **Administrador de credenciales de
Windows**; desde la 1.5.3, en un **archivo cifrado por Windows para tu usuario**, junto a los datos de la app.

Estos datos no salen de tu dispositivo salvo que tú los exportes o uses una sincronización (con iCloud o por carpeta).
Las copias de seguridad de tu sistema también pueden incluirlos.

Si usas las sesiones que sobreviven a un corte, la app crea un código al azar y lo usa en el servidor para reconocer tus
sesiones. No dice quién eres. En Mac, iPhone e iPad se guarda en el llavero de iCloud, si lo tienes activado, para que
tus otros dispositivos las encuentren; en Windows, en el Administrador de credenciales de ese equipo.

## Grabación de sesiones (opcional)

Viene apagada. Si la activas, NexoCMD guarda un archivo de texto por sesión con **todo lo que sale en el terminal**. Eso
incluye las órdenes que escribes, porque el servidor las repite en pantalla, y puede incluir datos confidenciales o de
otras personas. Las contraseñas que se piden sin mostrarlas no aparecen. Cada archivo lleva además el nombre de la
conexión, el usuario y el servidor.

Los archivos **no van cifrados por la app** y se guardan en la carpeta que elijas (en Windows, de serie,
`Documentos\NexoCMD\Registros`). Si esa carpeta se copia a la nube, por ejemplo con OneDrive o iCloud Drive, los
archivos se copian también. Puedes elegir que los de más de 7, 30 o 90 días se borren al empezar una grabación nueva, o
borrarlos tú cuando quieras.

## Sincronización con iCloud

En Mac, iPhone e iPad viene **activada** si usas iCloud en el dispositivo, y puedes apagarla en Ajustes. Con ella, tus
conexiones, carpetas, credenciales y claves (solo sus nombres y datos, sin contraseñas ni claves privadas), plantillas,
comandos guardados, el último estado o historial de cada servidor y, salvo que los quites, los servidores de confianza
se guardan en la **base de datos privada de tu propia cuenta de iCloud**, para tenerlos en tu Mac, iPhone e iPad. Se
guardan **cifrados**, y nosotros no podemos leerlos: no tenemos ningún servidor y no recibimos esos datos.

Quién tiene las claves de ese cifrado depende de tu cuenta de Apple. Con la protección normal de iCloud, las guarda
Apple. Si activas la [Protección de Datos Avanzada](https://support.apple.com/es-es/102651) de Apple, el cifrado pasa a
ser de extremo a extremo y solo tus dispositivos pueden leer el contenido. La dirección y el puerto de los servidores de
confianza forman parte del nombre interno de cada registro, que no va en esa parte cifrada.

Las contraseñas, claves privadas y frases de paso **no se sincronizan** salvo que actives también la opción de
guardarlas en el **llavero de iCloud**, que Apple cifra de extremo a extremo y sincroniza entre tus dispositivos.

Las carpetas que marques como «solo en este dispositivo» no se sincronizan. Puedes desactivar la sincronización en
cualquier momento, y borrar los datos de NexoCMD de iCloud desde los ajustes de iCloud de tu dispositivo.

## Sincronización con otros equipos por carpeta (opcional)

Para juntar tu biblioteca entre Windows, Mac, iPhone e iPad, puedes elegir en Ajustes una **carpeta tuya**: una carpeta
de OneDrive, iCloud Drive, Dropbox, un disco de red o un NAS. Cada equipo deja en ella un archivo **cifrado de extremo a
extremo** (AES-256-GCM) con tus conexiones, carpetas, credenciales y claves SSH (solo sus nombres y datos), plantillas,
comandos guardados, el nombre de cada equipo y, salvo que los quites, los servidores de confianza. La clave se crea en
tu equipo, se guarda solo en él (en el llavero; en Windows, en el Administrador de credenciales) y no se envía a nadie:
para añadir otro equipo escribes tú el código de recuperación (en iPhone e iPad también puedes escanear su código QR).
Nosotros no tenemos ningún servidor y no recibimos esos datos.

Las contraseñas, claves privadas y frases de paso **no van a la carpeta** salvo que actives **Incluir contraseñas y
claves privadas** en cada equipo (desde la versión 1.5.16 en Mac, iPhone e iPad y la 1.5.3 en Windows; viene apagado y
pide identificarte). Entonces viajan dentro del mismo archivo cifrado de extremo a extremo, solo entre los equipos que
también lo tienen activado; quien tenga el código de recuperación podría leerlas. Puedes apagarlo cuando quieras (las ya
copiadas siguen en los otros equipos). El servicio donde está la carpeta guarda los archivos cifrados y no puede
leerlos; sí puede ver que usas NexoCMD, cuántos equipos la usan, el tamaño de cada archivo y cuándo cambia. Puedes dejar
de sincronizar en cualquier momento y borrar la carpeta cuando quieras.

Lo que borras en un equipo se puede recuperar en los otros durante 30 días (los 200 más recientes, y mientras sigas
sincronizando); hasta entonces, cada uno conserva también sus contraseñas y claves.

## Conexiones de red

Aparte de la sincronización y de las consultas que se explican abajo, la app solo se conecta a los servidores que tú
configuras, para las funciones que tú usas (terminal, archivos, túneles, estado del servidor, escritorio remoto), y a
las direcciones que escribes en las herramientas de red. Si entras con la cuenta de un dominio, también se consulta a su
controlador. Los enlaces que abras se abren en tu navegador. Esas comunicaciones van directamente de tu dispositivo a su
destino, sin pasar por ningún servidor nuestro, y cifradas salvo que uses un protocolo que no cifra, como Telnet o FTP
sin TLS.

La barra de estado ejecuta en tu servidor comandos de **solo lectura** para mostrar CPU, memoria, disco y red; un
resumen se guarda en tu dispositivo (ver «Último estado del servidor») y, con la sincronización de iCloud, viaja cifrado
a tus otros dispositivos Apple. En Windows se queda en tu equipo. Nosotros no lo recibimos.

**Certificados:** al conectar por FTPS, el sistema puede preguntar a la autoridad que emitió el certificado del servidor
si sigue siendo válido. Quien recibe esa consulta ve tu dirección IP y de qué certificado se trata. En Windows, el
escritorio remoto usa el componente de Microsoft, que puede hacer consultas parecidas.

**Aviso de versiones nuevas:** al abrirse, y cada 2 horas mientras está abierta, la app pregunta a la App Store (en Mac,
iPhone y iPad) o a la Microsoft Store (en Windows) si hay una versión más reciente. La consulta lleva el identificador
público de la app y, como cualquier conexión a internet, tu dirección IP y datos técnicos como la versión de la app y
del sistema. No lleva nada de tu biblioteca ni pasa por ningún servidor nuestro. En las versiones actuales no se puede
desactivar.

## Portapapeles

En las sesiones de escritorio remoto, si tienes activado «Compartir portapapeles» (viene activado), el texto y los
archivos que copias se comparten entre tu dispositivo y el equipo remoto al que estás conectado. No pasa por ningún
servidor nuestro. Si eliges compartir una carpeta (Mac, iPhone y iPad) o tus unidades (Windows), el equipo remoto puede
leer y cambiar lo que hay en ellas mientras dura la sesión. En Windows también puedes dejarle usar tus tarjetas
inteligentes.

En el terminal, la app lee el portapapeles cuando tú pegas, y escribe en él cuando copias (o seleccionas texto, si
tienes activado «Copiar al seleccionar»). En Mac, iPhone e iPad, un servidor puede pedir que se copie un texto: de serie
se te pregunta, y puedes permitirlo siempre o bloquearlo. En Windows no pueden.

## Permisos

- **Archivos**: solo los que eliges para subir o importar (por ejemplo, una exportación de otra app de conexiones), y la
  carpeta Descargas en Mac para guardar descargas, capturas de pantalla y el texto del terminal.
- **Archivos en Windows**: los que eliges para subir, importar o exportar, y la carpeta donde se guardan tus descargas,
  capturas de pantalla y grabaciones.
- **Cámara** (iPhone y iPad): solo para leer el código QR al añadir un dispositivo a la sincronización por carpeta. No
  se guarda ni se envía ninguna imagen.
- **Face ID, Touch ID y Windows Hello**: para desbloquear la app o ver una contraseña, si lo usas. Lo comprueba el
  sistema; la app solo recibe si eres tú o no, nunca tu cara ni tu huella.
- **Notificaciones**: para avisarte de que ha terminado un comando largo. El aviso lo crea tu propio dispositivo, con el
  nombre de la conexión y del programa. Puedes apagarlo en Ajustes.
- **Fotos** (iPhone y iPad): solo para **añadir** una captura de pantalla cuando tú eliges guardarla ahí. La app no lee
  tu fototeca.
- **iCloud**: para la sincronización, si la tienes activada.
- **Carpeta de la sincronización**: solo la que eliges para sincronizar con otros equipos.
- **Red**: para conectar con tus servidores, también los de tu red local.

## Menores

La app es una herramienta profesional y no está dirigida a menores.

## Cambios

Si esta política cambia, publicaremos la nueva versión en esta página con su fecha.

## Contacto

Para cualquier pregunta sobre privacidad: **{{ site.contact_email }}**.

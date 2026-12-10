# Sitio de Ol Producciones: cambios y requisitos para reconstruirlo

Sitio actual: estático, en GitHub Pages. Repo público: djanalu2016-bit/ol-producciones-sitio. Dominio: pagina.olproducciones.com (CNAME a GitHub Pages, HTTPS activado). Desde el 9 de diciembre de 2026 la raíz olproducciones.com apunta al VPS de AzuraCast (168.235.88.243). Cuando el hosting propio esté activo se reconstruye tal cual desde estos archivos. No hay claves ni contraseñas en este repo.

## Archivos del repo
- index.html: toda la página (HTML, CSS y un script al final).
- ol-producciones-logo.svg: el logo (PNG de 900x259 dentro de un SVG). El original en PNG de 2207x635 con fondo transparente lo tiene Ana (Ol-Producciones-logo-slogan.png).
- favicon.svg: ícono de la pestaña (círculo del logo).
- CNAME: pagina.olproducciones.com (lo crea GitHub).
- LICENSE: "Todos los derechos reservados", Ol Producciones (ver Licencia).
Nota: GitHub web no deja subir PNG sueltos (error 400), por eso el logo va en SVG. En un hosting propio se puede usar el PNG directo.

## Reglas de marca y texto
- Se escribe "Ol Producciones" (O mayúscula, l minúscula). Ana y Osvaldo confirmaron esta forma. Nunca "OL" ni "O.L." (los lectores de pantalla dicen "onda larga" o lo deletrean mal).
- Nombres de archivo con "Ol", no "OL".
- Logo arriba del h1, con alt: "Ol Producciones, tu voz, tu música, tu radio, Ecuador". El h1 "Ol Producciones" se mantiene. Lema del logo: "TU VOZ, TU MÚSICA, TU RADIO." El título de la pestaña sigue "Ol Producciones: emisoras en línea".
- Todo el sitio es accesible: lectores de pantalla (NVDA, TalkBack), enlace "Saltar a las emisoras", foco visible, letra grande.

## Emisoras y orden
Orden alfabético en español (sin contar tildes) en todas las secciones, EXCEPTO dentro de Onda Digital FM, que mantiene su orden. Regla permanente para toda emisora nueva.
1. Secciones principales, en este orden: ASHX, Radiocentro Estéreo Digital, Radio Sarape, Radio Tuya, Región Latina. Radio Tuya (agregada el 7 de diciembre de 2026 por pedido de Ana, enlace https://radiotuya.net/envivo/; stream MP3 192 kbps verificado, sin logo encontrado). Radio Sarape (agregada el 6 de diciembre de 2026 por pedido de Ana): Saltillo, Coahuila, México; ahora suena por la API de Azura de su servidor.
2. Emisoras de Multiradios Ecuador (las descripciones se copian tal cual de https://multyradios.com/, incluidos sus errores de ortografía; Ana lo pidió el 6 de diciembre de 2026) (fuente: https://multyradios.com/, se acredita en el sitio; Radio Perla Guadalajara se omite por pedido de Ana): La Más Querida, La Voz de Crucita, Quiteña Stereo, Radio Cristo del Consuelo, Radio Toquilla Plus, Vanidad Plus. Descripciones cortas en palabras propias, no copiadas.
3. Límite FM: Límite FM Guadalajara, Límite FM Nacional. Descripción (de Rubén, tal cual): "Límite FM, la radio que tú escuchas hoy y siempre. Es una radio de música electrónica."
4. Onda Digital FM (orden fijo): Nacional, Guadalajara, Costa Rica. Descripción (de Rubén, tal cual): "Onda Digital FM, la radio más digital de la FM. Es una emisora crossover."

Enlaces de las transmisiones (verificados el 6 de diciembre de 2026; todos entregan audio):
- ASHX: https://s1.jcbroadcast.org/listen/ashx/radio.mp3
- Radiocentro Estéreo Digital: https://stream.zeno.fm/z3h4kaa6n98uv
- Logo de Radio Sarape (JPG de 300 px incrustado en index.html, enviado por Ana el 7 de diciembre de 2026): va en la portada (bajo el logo principal, enlazado a su sección) y debajo del título de su sección, con texto alternativo descriptivo.
- Logo de Región Latina (JPG de 360 px recortado del logo cuadrado que Ana envió el 17 de julio de 2026; mezcladora, micrófono y lema "la variación es el sabor"; sin referencia a ningún país): va en la portada y bajo el título de su sección, con texto alternativo.
- Radio Sarape: https://radio1.serviciosderadio.com/listen/radiosarape/radio.mp3 (MP3 192 kbps, verificado)
- Radio Tuya: https://radiotuya.net/envivo/ (MP3 192 kbps, verificado; /envivo sin barra final redirige a /envivo/)
- Región Latina: https://jcbroadcast.org:8000/regionlatina
- La Más Querida: https://streamtotal.net/proxy/querida/stream
- La Voz de Crucita: https://stream2.mcvhost.com/lavozdecrucita/
- Quiteña Stereo: https://streamtotal.net/proxy/wilson/stream
- Radio Cristo del Consuelo: https://stream.zeno.fm/qxhr822pq7zuv
- Radio Toquilla Plus: https://one.cloudstreaming.eu/proxy/radiomalchingui/stream
- Vanidad Plus: https://one.cloudstreaming.eu/proxy/vanidadfm/stream
- Límite FM Guadalajara: https://radio.serviciosderadio.com/listen/limite_fm_guadalajara/radio.mp3
- Límite FM Nacional: https://radio.serviciosderadio.com/listen/limite_fm/radio.mp3
- Onda Digital FM Nacional: https://radio.serviciosderadio.com/listen/onda_digital_fm/radio.mp3
- Onda Digital FM Guadalajara: https://radio.serviciosderadio.com/listen/onda_digital_fm_guadalajara/radio.mp3
- Onda Digital FM Costa Rica: https://radio.serviciosderadio.com/listen/onda_digital_fm_costa_rica/radio.aac

## Reproductores (todos iguales)
- Un <audio controls> por emisora, con aria-label "Reproductor de X", más un botón-enlace "Abrir la transmisión de X directamente". Sin autoplay.
- preload="none" al cargar la página. Al tocar, pasar el puntero, enfocar (Tab) o entrar a los botones de volumen de ese reproductor, solo ese pasa a preload="auto" y abre la conexión. Así al dar play suena casi al instante (medido: 9 ms con el reproductor calentado frente a 2.3 s sin calentar).
- Al empezar a sonar, si el navegador acumuló más de 1.5 s de retraso, salta al borde en vivo.
- Botones de volumen debajo de cada reproductor: grupo "Volumen de X" con "Subir volumen" y "Bajar volumen" (nombre accesible "Subir volumen de X" / "Bajar volumen de X"), pasos de 10%, texto con aria-live="polite" que anuncia "Volumen 80%", "Volumen 100%, máximo" o "Volumen 0%, silencio". En iPhone el navegador no permite cambiar el volumen por programa; ahí se usan los botones del teléfono.
- Una emisora a la vez: al empezar una, se pausan las demás.
- Regla para toda emisora nueva: mismo reproductor, volumen y pausa de las demás; se inserta en orden alfabético (salvo dentro de Onda Digital FM).

## Servicios y precios (finales, de Ana)
- Planes de stream: sin precio publicado, pedir información por correo. El texto de tres planes que propuso Rubén se publicó unos minutos el 10 de diciembre de 2026 y se retiró el mismo día: no se publican precios ni prestaciones sin confirmar plataforma, capacidad real, impuestos y soporte. El texto queda en borrador, fuera del sitio.
- Publicidad en nuestras radios: $90 al mes.
- Grabación y edición de spot publicitario: $50 por el trabajo completo, se paga aparte de la publicidad en la radio.
- Producciones musicales: $100.
- Servicios de DJ: desde $150 (DJ y animación para fiestas).
- Cada servicio tiene un enlace de correo a contacto@olproducciones.com con asunto propio.
- Aplicaciones: descarga de Ol Producciones para Android (Ol-Producciones.apk, última versión en el repo público ol-producciones-app) y contacto.

## Formulario "Contrata nuestros servicios" (sugerencia de Rubén, aprobada por Ana)
- Sección antes de Aplicaciones. Campos con etiqueta: Nombre, Correo o teléfono, Servicio (Publicidad en la radio, Grabación y edición de spot publicitario, Producciones musicales, Servicio de DJ, Planes de stream, Otro) y Mensaje. Todos obligatorios, con aria-required. El script avisa en una región aria-live qué campo falta y pone el foco ahí.
- Envío por correo a contacto@olproducciones.com con FormSubmit (https://formsubmit.co/contacto@olproducciones.com): gratis, sin cuenta ni claves en el repo. Se manda con un POST normal del formulario (no AJAX: el envío AJAX de FormSubmit lo bloquea Cloudflare desde otro dominio). Campos ocultos: _subject, _captcha=false (el captcha de FormSubmit no es accesible), _template=table, _next (vuelve al sitio con ?enviado=1#contrata, donde se anuncia "Gracias. Recibimos tu mensaje. Te responderemos pronto.") y _honey (anti spam). Si el contacto es un correo, se agrega _replyto.
- FormSubmit necesita una activación única: en el primer envío manda un correo a contacto@olproducciones.com con un enlace "Activate Form". Hasta que se haga clic, los envíos quedan retenidos y se entregan después. Quien lea ese buzón debe hacer clic. Después FormSubmit manda un código aleatorio que se puede poner en lugar del correo en la URL del formulario, para no mostrar el correo.
- En un hosting propio, esto se puede cambiar por envío directo desde el servidor al mismo correo, con los mismos campos y mensajes.

## Pedir canción, mensajes y "Ahora suena" (por emisora)
- Cada reproductor tiene debajo dos bloques desplegables (details/summary): "Pedir una canción en X" (Tu nombre *, Canción *, Artista, Dedicatoria opcional) y "Enviar un mensaje a X" (Tu nombre opcional, Tu mensaje *). Mismo mecanismo que el formulario de servicios (FormSubmit, POST normal, sin captcha, honeypot). Campos ocultos: Emisora (nombre de la emisora), Tipo, _subject ("Pedido de canción en X" / "Mensaje de oyente para X"), _next (vuelve a ?ok=<id>#<id>, abre el bloque y anuncia "Gracias. Recibimos tu pedido de canción / mensaje."). Validación con aviso aria-live y foco en el campo que falta. La activación de FormSubmit del correo contacto@ es la misma de arriba y es necesaria para que lleguen.
- "Ahora suena": línea con aria-live="polite" debajo del volumen, "Ahora suena: artista - canción". Solo se consulta la emisora que está sonando y se borra al pausar. Se actualiza solo cuando cambia el texto. Si el dato es "pausa", vacío o el nombre de la emisora repetido, no se muestra como canción; si la emisora no da el dato, dice "Esta emisora no envía el dato de la canción que suena."
- Fuentes del dato por emisora (verificadas en vivo el 6 de diciembre de 2026):
  - AzuraCast (API pública con CORS, se consulta cada 15 s): ASHX (https://s1.jcbroadcast.org/api/nowplaying/ashx); Límite FM Nacional, Límite FM Guadalajara, Onda Digital FM Nacional, Guadalajara y Costa Rica (https://radio.serviciosderadio.com/api/nowplaying/<codigo>: limite_fm, limite_fm_guadalajara, onda_digital_fm, onda_digital_fm_guadalajara, onda_digital_fm_costa_rica).
  - Zeno (EventSource, se actualiza solo): Radiocentro Estéreo Digital (z3h4kaa6n98uv) y Radio Cristo del Consuelo (qxhr822pq7zuv), vía https://api.zeno.fm/mounts/metadata/subscribe/<id>.
  - Metadatos ICY dentro del stream (se lee cada 20 s con una conexión corta): La Voz de Crucita (metaint 16000). Esta emisora manda textos poco útiles (por ejemplo un nombre de archivo).
  - Sin dato accesible desde el navegador: La Más Querida, Quiteña Stereo, Vanidad Plus, Radio Toquilla Plus (servidores Shoutcast detrás de un proxy que no permite leer los metadatos desde otro sitio) y Región Latina (servidor propio sin CORS). En un hosting propio con servidor se podrían leer del lado del servidor (ICY) y mostrarlos.
- Si el artista y la canción son el mismo texto (por ejemplo "Vatos Regios - Vatos regios"), se muestra una sola vez: "Ahora suena: Vatos Regios" (regla de Ana, 6 dic 2026).
- Cualquier emisora nueva: agregar su fuente de "ahora suena" si existe (atributo data-np del audio: azura:URL, zeno:ID o icy:URL|metaint) y sus dos formularios.

## Planes de stream (en borrador, sin publicar)
Texto que propuso Rubén por su asistente (recibido el 10 de diciembre de 2026 a las 04:57). Se publicó unos minutos ese mismo día y se retiró: no va al sitio hasta confirmar las condiciones. Se conserva aquí solo como borrador.
- Inicio, $5 al mes: hasta 200 oyentes al mismo tiempo, audio de hasta 128 kilobits por segundo, 5 GB para AutoDJ.
- Crecimiento, $9 al mes: hasta 500 oyentes al mismo tiempo, audio de hasta 192 kilobits por segundo, 15 GB para AutoDJ.
- Profesional, $15 al mes: hasta 1.000 oyentes al mismo tiempo, audio de hasta 320 kilobits por segundo, 30 GB para AutoDJ.
- Los tres incluirían emisión en directo, AutoDJ, estadísticas de audiencia y reproductor para insertar en la web.
Antes de publicar hay que confirmar con Rubén: en qué plataforma se prestan, si la capacidad de oyentes es real y garantizada, si los precios incluyen impuestos y qué soporte se da. Mientras no esté confirmado, la sección del sitio sigue diciendo que no hay precio publicado y que se pida información por correo.
Dato para la decisión: MCVHost, donde ya están los streams de Ana, publica hoy planes más baratos y con más capacidad que estos (https://mcvhost.com/es/order/radio).

## Sugerencias de Rubén
Todas las que lleguen por su asistente (vía Main) se aplican y se anotan aquí. Hasta ahora: las descripciones de Límite FM y Onda Digital FM, y el formulario de contratación.

## Licencia (regla permanente, de Ana)
- Todo lo de Ol Producciones va con una licencia restrictiva "Todos los derechos reservados", a nombre de Ol Producciones. Titulares (regla de Ana, 6 dic 2026): Osvaldo Luis Ortiz Martínez y Ana Lucía Núñez Iza, ambos, en nombre de Ol Producciones. Va igual en los términos y la licencia dentro de las apps (Android y Windows), en la app de la nube y en el LICENSE de cada repo. Nunca abierta (ni MIT ni otra). Texto corto en el archivo `LICENSE` de cada repo (sitio y app). No se usa, copia ni modifica nada sin permiso escrito de Ol Producciones.
- Los repos siguen PÚBLICOS (regla de siempre) y la clave de firma (keystore) nunca va en un repo ni en un zip.
- Se aplica a toda actualización futura, del sitio y de las apps.
- Las versiones que ya se hayan publicado o entregado antes con otra licencia (por ejemplo MIT) siguen con esa licencia para quienes ya las recibieron.

## Reglas para todas las apps (de Ana, 6 dic 2026)
- Solo se envían versiones oficiales de lanzamiento (release). Nunca versiones de prueba.
- Los instaladores son automáticos y no muestran ni piden aceptar términos de licencia (ya están aceptados).
- La actualización automática sigue activada.
- Aplica a la app de la nube y a la app de radio (Android y Windows), y a toda versión futura.

## Actualización automática de las apps (regla de Ana, 6 dic 2026)
- Todas las apps (radio Android, radio Windows y la nube) se actualizan solas, para no tener que mandar instaladores otra vez. Cada release publica: el archivo de versión en el repo público (version.json para Android; version-windows.json para la radio de Windows; version-nube-windows.json para la nube) y el instalador como adjunto de una GitHub Release (con el nombre exacto, sin prefijos como "1-"). El archivo de versión se publica DESPUÉS del instalador, con el SHA-256 del archivo.
- Radio Windows: busca a los 20 s de abrir y cada 90 minutos, descarga, verifica el SHA-256 y ejecuta el instalador con /actualizar, que no pregunta nada; espera a que la radio se detenga y vuelve a abrir la app.
- Radio Android: busca al abrir y con una tarea del sistema cada 1 a 1,5 horas, verifica el SHA-256 y usa PackageInstaller. Android no permite una instalación 100 % silenciosa en todos los teléfonos: la primera vez pide permiso de "instalar apps desconocidas" y, según la versión de Android, pide confirmar.
- Se manda a la gente solo versiones oficiales, nunca de prueba; el instalador de Windows es automático y no muestra términos.

## Pendiente o para el hosting
- Cuando el sitio deje de ser estático, mover estos archivos tal cual y mantener las reglas de arriba.
- No mover DNS, cuentas ni hosting sin permiso de Ana.

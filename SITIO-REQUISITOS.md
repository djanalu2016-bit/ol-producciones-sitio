# Sitio de Ol Producciones: cambios y requisitos para reconstruirlo

Sitio actual: estático, en GitHub Pages. Repo público: djanalu2016-bit/ol-producciones-sitio. Dominio: olproducciones.com (DNS apuntando a GitHub Pages, HTTPS activado). Cuando el hosting propio esté activo se reconstruye tal cual desde estos archivos. No hay claves ni contraseñas en este repo.

## Archivos del repo
- index.html: toda la página (HTML, CSS y un script al final).
- ol-producciones-logo.svg: el logo (PNG de 900x259 dentro de un SVG). El original en PNG de 2207x635 con fondo transparente lo tiene Ana (Ol-Producciones-logo-slogan.png).
- favicon.svg: ícono de la pestaña (círculo del logo).
- CNAME: olproducciones.com (lo crea GitHub).
Nota: GitHub web no deja subir PNG sueltos (error 400), por eso el logo va en SVG. En un hosting propio se puede usar el PNG directo.

## Reglas de marca y texto
- Se escribe "Ol Producciones" (O mayúscula, l minúscula). Ana y Osvaldo confirmaron esta forma. Nunca "OL" ni "O.L." (los lectores de pantalla dicen "onda larga" o lo deletrean mal).
- Nombres de archivo con "Ol", no "OL".
- Logo arriba del h1, con alt: "Ol Producciones, tu voz, tu música, tu radio, Ecuador". El h1 "Ol Producciones" se mantiene. Lema del logo: "TU VOZ, TU MÚSICA, TU RADIO." El título de la pestaña sigue "Ol Producciones: emisoras en línea".
- Todo el sitio es accesible: lectores de pantalla (NVDA, TalkBack), enlace "Saltar a las emisoras", foco visible, letra grande.

## Emisoras y orden
Orden alfabético en español (sin contar tildes) en todas las secciones, EXCEPTO dentro de Onda Digital FM, que mantiene su orden. Regla permanente para toda emisora nueva.
1. Secciones principales, en este orden: ASHX, Radiocentro Estéreo Digital, Región Latina.
2. Emisoras de Multiradios Ecuador (fuente: https://multyradios.com/, se acredita en el sitio; Radio Perla Guadalajara se omite por pedido de Ana): La Más Querida, La Voz de Crucita, Quiteña Stereo, Radio Cristo del Consuelo, Radio Toquilla Plus, Vanidad Plus. Descripciones cortas en palabras propias, no copiadas.
3. Límite FM: Límite FM Guadalajara, Límite FM Nacional. Descripción (de Rubén, tal cual): "Límite FM, la radio que tú escuchas hoy y siempre. Es una radio de música electrónica."
4. Onda Digital FM (orden fijo): Nacional, Guadalajara, Costa Rica. Descripción (de Rubén, tal cual): "Onda Digital FM, la radio más digital de la FM. Es una emisora crossover."

Enlaces de las transmisiones (verificados el 6 de diciembre de 2026; todos entregan audio):
- ASHX: https://s1.jcbroadcast.org/listen/ashx/radio.mp3
- Radiocentro Estéreo Digital: https://stream.zeno.fm/z3h4kaa6n98uv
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
- Planes de stream: sin precio publicado, pedir información por correo.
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

## Planes de stream (pendiente)
Rubén enviará sugerencias de texto para "Planes de stream". Se publican tal cual las dé (autorizado por Ana) y se anotan aquí. Hoy dice: sin precio publicado, escribe para información.

## Sugerencias de Rubén
Todas las que lleguen por su Instinct (vía Main) se aplican y se anotan aquí. Hasta ahora: las descripciones de Límite FM y Onda Digital FM, y el formulario de contratación.

## Pendiente o para el hosting
- Cuando el sitio deje de ser estático, mover estos archivos tal cual y mantener las reglas de arriba.
- No mover DNS, cuentas ni hosting sin permiso de Ana.

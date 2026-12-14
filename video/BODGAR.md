# Videos de bodgar.dev

Un video al día, los 7 días de la semana, para las redes de bodgar.dev. Plataformas a la medida en español (clínicas de fisioterapia y bodegas) y, en su propia cuenta, mantenimiento de apps en inglés. Viven en este repo porque reutilizan la maquinaria de Pasas: Playwright, ffmpeg, Resend y GitHub Actions.

> **En pausa desde el 14 de diciembre de 2026 (decisión de Bodgar).** Ya no sale un video diario ni se publica en Instagram o TikTok: los reels orgánicos tenían 4 a 12 vistas en Instagram, ningún seguidor nuevo, y TikTok no mandaba visitas a bodgar.dev. Lo que trae clientes son los anuncios con un video específico y formulario. Ahora el lote de cada viernes hace **2 videos para anuncio** (ver «Videos para anuncios» al final). La tarea programada del correo diario está apagada. El calendario de abajo queda como historia.

## Cómo llega cada mañana

1. Una tarea programada de Claude dispara el workflow **"Videos de bodgar.dev"** (`.github/workflows/bodgar-videos.yml`) todos los días a las 06:40, hora de México, y confirma que terminó bien. Los horarios propios de GitHub (06:47, 07:23, 07:53) quedan solo de respaldo: en este repo GitHub los retrasa horas o se los salta. Si el correo del día ya salió, los respaldos no hacen nada.
2. Lee `data/bodgar/AAAA-MM-DD.json` (fecha de hoy) y su plantilla en `templates/bodgar/`.
3. Genera el reel **sin voz** (con pista de audio en silencio), su **portada** y la **story** del día, y los manda por correo a `BODGAR_EMAIL_TO` (si no existe, a `ARCADE_EMAIL_TO`). El correo trae la descripción para copiar, los comandos de la Terminal para la voz, la dirección del sticker de enlace de la story y el guion de voz.
4. Bodgar le pone la voz en su Mac con `tools/ponvoz.py` y publica a las **12:30 PM**.

Si no hay JSON para ese día, llega un correo corto avisando. Cada correo dice cuántos videos quedan programados; con 3 o menos, toca pedir el lote de la siguiente semana.

**Para rehacer o probar** sin esperar la hora: Actions → "Videos de bodgar.dev" → Run workflow (fecha opcional; `enviar` en falso para solo bajar los archivos de la corrida).

**Videos extra fuera del calendario** (por ejemplo, un sector nuevo como idiomas): el JSON va en `data/bodgar/extra/<nombre>.json` (no cuenta como programado) y se manda con Run workflow → `data` = `data/bodgar/extra/<nombre>.json`. Uno por corrida, y espera a que termine antes de lanzar el siguiente: GitHub deja solo una corrida en espera y cancela las demás.

## Calendario

Desde el 23 de noviembre de 2026 (decisión de Bodgar del 18 nov): **bodegas sale** del calendario y se queda en salud y educación.

| Día | Publicación | Cierre (landing) |
|---|---|---|
| Lunes | Fisioterapia | `bodgar.dev/plataformas/fisioterapia` |
| Martes | Dentistas | `bodgar.dev/plataformas/dentistas` |
| Miércoles | Psicología | `bodgar.dev/plataformas/psicologia` |
| Jueves | Educación (academias de idiomas) | `bodgar.dev/plataformas/idiomas` |
| Viernes | Fisioterapia: caso práctico (la cuenta, lo primero que construiría, qué mediría) | `bodgar.dev/plataformas/fisioterapia` |
| Sábado | Dentistas (otra copia adaptada de fisio) | `bodgar.dev/plataformas/dentistas` |
| Domingo | Psicología (otra copia adaptada de fisio) | `bodgar.dev/plataformas/psicologia` |

Desde el 30 de noviembre de 2026 (decisión de Bodgar): **video todos los días, sábado y domingo incluidos.**

- **Las direcciones de cada sector las fijó Bodgar el 18 nov** (`/plataformas/<sector>`, sin acentos): fisioterapia, dentistas, psicologia, idiomas. Los videos usan siempre la del sector aunque la landing todavía no esté publicada; Bodgar la construye con esa dirección.
- **Dentistas y psicología copian todo fisio.** Cada video de fisio (incluidos los casos prácticos de fisio) se pasa, uno por uno y en el orden en que se publicaron, a dentistas y a psicología: misma estructura, misma cuenta y mismo problema, pero con la historia, las palabras y las escenas de ese consultorio (sillón, limpieza cada 6 meses, presupuesto de tratamiento; sesión semanal, inasistencia, recibo). El JSON lleva `"origen": "<nombre del video de fisio>"`; el siguiente a adaptar es el video de fisio más antiguo que todavía no tenga versión de ese sector. Si un problema de fisio no tiene sentido en ese sector, se salta y se anota por qué en el resumen.
- **Nunca un día vacío** (decisión de Bodgar del 30 nov; reemplaza la regla de «no forzar»). Si un sector ya no tiene problema nuevo en las tarjetas de su landing, en este orden: (1) escribe otro problema real del sector que no esté en las tarjetas, sin repetir uno ya publicado; (2) si no hay, toma un JSON de `data/bodgar/extra/` de ese sector que nunca se haya mandado y pásalo a la fecha; (3) si tampoco, adapta a ese sector un video de otro sector que no tenga versión ahí. Nunca se deja una fecha sin JSON y nunca se reprograma un video que ya se publicó. Sigue sin inventarse nada: las reglas de abajo aplican igual.
- **Psicología, más estricto**: la decisión clínica es del psicólogo; nunca notas, diagnósticos ni datos de un paciente en pantalla; nada de "retener" pacientes (se dice seguimiento, si el paciente quiere); nada sobre crisis o riesgo; nada que prometa resultados terapéuticos.
- **Dentistas**: la decisión del tratamiento es del dentista; nada de precios de tratamientos como promesa (las cifras son ejemplo).
- Una sola hora: **12:30 PM**.
- Mezcla aproximada: **70% "estás perdiendo dinero aquí", 30% "podrías ganar o crecer haciendo esto"**, contada sobre la semana.
- Ninguna publicación repite el problema de las 3 anteriores del mismo sector.

## La fórmula de cada video

"Esto te pasa" → cuánto te puede costar → cómo lo resolvería → qué ganas → bodgar.dev

- **Un solo problema por video.** Nada de "5 funcionalidades de mi software".
- Contado como **historia**, con una persona o una situación concreta (Sofía, "son las 10:15").
- **Escenas recreadas e ilustradas**, como en Pasas: chat, agenda, factura, portal, notificación. Nunca capturas de la landing.
- **Una frase corta por escena** en pantalla (título de 2 a 6 palabras). Sin subtítulos largos.
- Cifras siempre **marcadas como ejemplo**, en el título o en la tarjeta. Al cierre: "Las cifras del video son un ejemplo, no un resultado."
- Sin testimonios, sin clientes inventados, sin logos ajenos. Nombres de personas y negocios genéricos (Sofía M., Moda Luna, Café Tierra).
- Nada que prometa resultados; en salud, la decisión clínica es del profesional (fisioterapeuta, dentista o psicólogo: "tú decides cuándo").
- Sin WhatsApp como canal automático del producto; se dice "mensaje" o "aviso".
- Cierre: la landing del sector (ver Calendario; apps: `bodgar.dev`) y "Diagnóstico sin costo" o "Revisión sin costo".
- 8 a 10 escenas, 40 a 55 segundos.

## Hacer un video

### 1. El JSON (`data/bodgar/AAAA-MM-DD.json`)

```jsonc
{
  "fecha": "2026-10-20",
  "dia": "martes",
  "linea": "Bodegas · pérdida",               // aparece en el asunto del correo
  "plantilla": "bodegas-sin-facturar.html",   // en templates/bodgar/
  "nombre": "bodegas-sin-facturar",           // nombre del archivo
  "url": "bodgar.dev/plataformas/bodegas",
  "idioma": "es-MX",                          // apps: "en-US"
  "portada": {                                // portada del reel (templates/bodgar/portada.html)
    "etiqueta": "Bodegas y 3PL",
    "titulo": "Hiciste el trabajo. *Nadie lo facturó.*",   // *énfasis* en terracota
    "dato": { "num": "≈ $8,600", "texto": "al mes en servicios sin cobrar", "tipo": "perd" }   // "gana" en verde; opcional
  },
  "story": {                                  // story del día (templates/bodgar/story.html); sin dato, usa el de la portada
    "chip": "Nuevo reel",                     // opcional
    "titulo": "¿Cuánto trabajo *no cobraste* este mes?",
    "texto": "Una línea que invite a ver el reel."
  },
  "post": "Texto para publicar, con hashtags al final",
  "escenas": [
    { "id": "trabajo", "voz": "Lo que se dice en esta escena.", "titulo": "Tu equipo hizo el trabajo" }
  ]
}
```

Cada escena dura lo que tarda en decirse su `voz` (15.5 letras por segundo + medio segundo), mínimo 2.2 s; la última, 1.8 s más. El texto de voz y los tiempos van dentro del MP4 para la voz.

### 2. La plantilla (`templates/bodgar/<nombre>.html`)

Carga `base.css` y `base.js`. La base ya trae: lienzo 1080×1920, colores y letras de bodgar.dev, títulos por escena (`id="t-<id>"`, el texto en `<h1>` con la parte importante en `<em>`), tarjetas (`.card`, `.ccab`, `.fila`, `.total`), teléfono (`.phone`, `.scr`, `.pant`), el rayo del giro (`.giro`), el cierre (`#fin`, `#url`) y el dedo que toca (`#tap`, `#ripple`).

La plantilla define `window.escena(t)`: anima lo suyo con `S[id]`/`E[id]` (inicio y fin de cada escena, en segundos) y devuelve `true` mientras el dedo esté tocando. Ayudas: `bloque(el, desde, hasta, t)`, `aparece(id, t, segundo)`, `pop(el, t, segundo)`, `cuenta(t, inicio, dur, hasta)`, `pesos(n)`, `toque(t, segundo, el)`, `giro(el, t, id)`. Si necesita armar algo al inicio, `window.prepara()`.

Zona segura: nada importante debajo de y=1560 (botones de Reels y TikTok). La portada pone lo importante dentro del recorte 4:5 del perfil (y 285–1635); la story deja libre arriba de y=260 y abajo de y=1640, y deja libre la zona de abajo para el sticker de enlace. Ejemplos: `bodegas-sin-facturar.html`, `fisio-despues-alta.html`, `caso-aseguradoras.html`.

### 3. Revisar y generar

```bash
cd video
node src/bodgar.mjs --fecha 2026-10-20 --revisar   # un PNG por escena en salida/bodgar/
node src/bodgar.mjs --fecha 2026-10-20             # el MP4 sin voz (~2 min)
```

Revisa los PNG antes de dar por bueno un video: que nada se salga de la tarjeta, que los números cuadren entre escenas y que ninguna cifra quede sin "ejemplo".

### 4. Subir

El lote de cada semana (los JSON de `data/bodgar/` y las plantillas **nuevas** de `templates/bodgar/`) va **directo a `main`**, sin PR: el workflow solo ve lo que está en `main`, y esos archivos no tocan nada de Pasas. El mensaje del commit lleva **`[skip ci]`**: sin eso, Vercel vuelve a publicar pasas.mx con cada subida (ver `ignoreCommand` en `vercel.json`). Lo que sí va por rama y PR: `base.css`, `base.js`, `portada.html`, `story.html`, `src/bodgar.mjs`, `tools/ponvoz.py`, el workflow y cualquier archivo de Pasas.

## El lote semanal (automático)

Una tarea programada de Claude corre cada **viernes ~4:56 PM** (hora de México): escribe los 7 videos del sábado siguiente al viernes de la otra semana con este calendario y estas reglas, revisa sus cuadros, genera cada uno para confirmar que no falla, los sube a `main` y deja un resumen. Si ya existe el JSON de un día, ese día no se toca.

## La voz, en la Mac

`tools/ponvoz.py` lee del MP4 el texto y los tiempos de cada escena, genera la voz de cada una, la coloca al inicio de su escena (acelerándola hasta 1.3x si no cabe) y saca `<video>-voz.mp4` sin volver a codificar la imagen.

Una sola vez:

```bash
brew install ffmpeg
python3 -m pip install edge-tts
mkdir -p ~/Movies/bodgar-videos   # y copia ahí ponvoz.py
```

Cada mañana: guarda el MP4 del correo en `~/Movies/bodgar-videos` y corre

```bash
cd ~/Movies/bodgar-videos && python3 ponvoz.py
```

- Voz por omisión: **Jorge** (`es-MX-JorgeNeural`). Mujer: `--voz dalia`. Apps en inglés: `--voz en-US-GuyNeural` (o cualquier voz de `edge-tts --list-voices`).
- Sin internet: `--motor say` usa las voces de México de la Mac (Paulina o Juan; mejor la versión mejorada, que se baja en Configuración → Accesibilidad → Contenido leído → Voz del sistema → Administrar voces).
- edge-tts usa el servicio de lectura en voz alta de Microsoft Edge; no es un servicio oficial con contrato. Si algún día deja de funcionar, `--motor say` sigue funcionando, o se graba la voz con el guion que trae el correo.

## Videos para anuncios (desde el 14 dic 2026)

- El lote de cada viernes escribe **2 videos** pensados para correr como anuncio con formulario en Meta: uno de fisioterapia y uno de dentistas, salvo que Bodgar pida otro sector.
- El JSON va en `data/bodgar/extra/anuncio-AAAA-MM-DD-<nombre>.json` y se manda por correo con Run workflow → `data` = esa ruta (uno por corrida, esperando a que termine el anterior).
- Misma fórmula y mismas reglas que arriba, con dos cambios: el problema tiene que entenderse en los **primeros 3 segundos** (es lo que decide si alguien se queda en un anuncio) y el cierre invita a dejar sus datos para un diagnóstico sin costo; la landing del sector sigue en pantalla.
- No se publican en Instagram ni TikTok. Bodgar elige en Ads Manager cuál probar.


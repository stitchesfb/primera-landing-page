# Video 11 — Los 3 Shorts (vertical 1080×1920)

**Estado:** entregados para revisión de Orlando. **No se publicó ni programó nada.**
**Fecha:** 2026-12-02
El video largo no se tocó. No se generó voz nueva — los 3 Shorts se extrajeron directamente de la narración completa ya aprobada (`video_011_narracion_completa_sin_musica.mp3`), usando `timeline.json` (los 35 párrafos con su tiempo real, reconstruido con los mismos desplazamientos internos ya verificados para el SRT del largo) y las herramientas ya existentes del canal (`lib/shorts.mjs`, `lib/shortsRender.mjs`).

## Extracción — párrafos marcados en el guion

Cada Short usa el rango de párrafos marcado `[INICIO SHORT N]`/`[FIN SHORT N]` en el guion aprobado:

| Short | Párrafos | Extracción (voz, en el tiempo de la narración) | Entrada | Salida | Duración con cierre |
|---|---|---|---:|---:|---:|
| 1 — ¿Llegas cansado a diciembre? | 5–6 | 100,702s–132,542s | 0,018s | 0,900s | **36,758s** |
| 2 — ¿Qué te pesa cuando apagas la luz? | 9–10 | 181,838s–213,758s | 0,600s | 0,900s | **37,420s** |
| 3 — ¿Te cuesta seguir esperando? | 14–15 | 299,602s–331,602s | 0,320s | 0,900s | **37,220s** |

`planearShort()` tomó el respiro de entrada y salida del silencio real alrededor de cada rango (nunca más de la mitad del hueco disponible), y acortó a 2,5s como máximo el único interludio interno de cada Short (la pausa entre los dos párrafos) si hubiera sido más largo — ninguno de los tres lo necesitó, los interludios internos ya eran cortos (0,88s y 0,44s). Las palabras de cada párrafo se copiaron del audio original sin reprocesar; el "Amén" final de los tres se verificó completo con `silencedetect` fino en el archivo ya renderizado.

## Tratamiento visual

Misma imagen ya usada en el video largo para la escena que suena en ese momento de la narración (Short 1 y 2 caen dentro de la escena "biblia abierta"; el Short 3 empieza justo cuando el largo pasa a la escena "teléfono"), recortada a 9:16 centrada en el punto de interés (`foco` del preset nocturno). Un solo zoom lento (+5% a lo largo de todo el Short) y partículas verticales (82, período 24s) — mismo criterio ya usado en los Shorts de videos anteriores.

- **Rótulo inicial** (gancho, 0–4s, anclado arriba): la propia pregunta de apertura de cada Short.
- **Subtítulos** (quemados, anclados abajo): agrupados por pausa natural de la frase, medidos con el mismo medidor de tinta real (`crearMedidor`/`disponerTexto`) que ya usan los Shorts del canal — máx. 2 líneas, nunca se salen del área segura.
- **Invitación de cierre** (últimos 4s, sin locución, música sola): "Mira la oración completa en nuestro canal."
- Ninguna miniatura quemada — YouTube genera el fotograma de portada automáticamente.

Verificado con `validarOverflow` (0 problemas en los 3) y `validarSeparacion` en cada momento real en que el gancho y un subtítulo conviven en pantalla (no en un instante arbitrario): el hueco mínimo encontrado fue de 1160px, muy por encima del margen exigido (120px) — la única alerta de un primer chequeo a los 2,0s resultó ser el espacio entre las dos líneas del propio gancho, no un choque con el subtítulo.

## Audio

Voz extraída tal cual de la narración aprobada (sin reprocesar). Música **`touching_moment.mp3`** — misma pista y ducking plano −23dB del video largo, con una cama propia por Short (no recortada del largo, para no heredar ningún corte ni costura de bucle). Fundido de entrada 1,0s, fundido de salida 1,5s.

## Verificación técnica

Decodificación completa sin errores en los 3. Estructura MP4 revisada con `lib/mp4.mjs`: `moov` antes que `mdat` (faststart) y primer fotograma llave en la muestra 1 en las 3 pistas de video y audio. 1080×1920, 30fps, h264/aac.

| Short | Duración | SHA-256 |
|---|---:|---|
| short1 | 36,767s | `a0c07889d3e53eb6065ca7288c5e6373acfcf182abe3a316f31e634af30d35ec` |
| short2 | 37,433s | `e942b42cec5d4306c6d45f6dc7bb3f17bee0a2d59610beecd69c32d3d89ab90c` |
| short3 | 37,233s | `e25275af53fc917baa6105dbe63aa4a1ce860e615cc73126fd3d2c1b1502d43b` |

## Paquete de publicación (para copiar)

### Short 1 — "¿Llegas cansado a diciembre?"

- **Título:** ¿Llegas cansado a diciembre?
- **Descripción:** Una oración breve para entregarle a Dios el cansancio de hoy y empezar el Adviento en calma, basada en Isaías 9. Mira la oración completa en nuestro canal. #OracionDeLaNoche #Adviento #Shorts
- **Etiquetas:** oracion corta, adviento, isaias 9, cansancio, navidad, shorts cristianos, oracion biblica, descanso

### Short 2 — "¿Qué te pesa cuando apagas la luz?"

- **Título:** ¿Qué te pesa cuando apagas la luz?
- **Descripción:** Una oración breve para esta noche, cuando queda la casa en silencio y vuelve lo que preocupa, basada en Isaías 9. Mira la oración completa en nuestro canal. #OracionDeLaNoche #Adviento #Shorts
- **Etiquetas:** oracion corta, adviento, isaias 9, esperanza, noche, shorts cristianos, oracion biblica, descanso

### Short 3 — "¿Te cuesta seguir esperando?"

- **Título:** ¿Te cuesta seguir esperando?
- **Descripción:** Una oración breve para quien todavía espera una respuesta, basada en Isaías 9 y el Príncipe de Paz. Mira la oración completa en nuestro canal. #OracionDeLaNoche #Adviento #Shorts
- **Etiquetas:** oracion corta, adviento, isaias 9, esperanza, paciencia, shorts cristianos, oracion biblica, confianza

**Miniatura de los Shorts:** no aplica — YouTube genera automáticamente el fotograma de portada a partir del propio video vertical.

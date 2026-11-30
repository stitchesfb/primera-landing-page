# Video 11 — Master completo (1080p)

**Estado:** entregado para revisión de Orlando. **No se publicó ni programó nada.**
**Fecha:** 2026-11-30
**Audio base:** `video_011_narracion_completa_sin_musica.mp3` (aprobada), **sin modificar en ningún momento** — solo se le añadió música por encima.

## Escenas y transiciones

Siete escenas (la vela se repite en la apertura y en el cierre), cada una disparada por una frase concreta del guion, no por un tiempo aproximado:

| # | Escena | Imagen | Entra en | Disparador |
|---|---|---|---:|---|
| 1 | Vela | `E01_vela.webp` | 0:00 | Apertura |
| 2 | Biblia abierta | `E04_biblia_abierta.webp` | 0:47,46 | «En Isaías, capítulo nueve, versículo dos, leemos...» |
| 3 | Teléfono junto a la cama | `E02_telefono.webp` | 4:38,72 | «Hay esperas que ocupan más espacio...» (inicio bloque 04, tras la pausa real 03→04) |
| 4 | Familia en la mesa | `E03_mesa_familiar.webp` | 6:29,51 | «Con diciembre llegan también los planes de familia» (inicio bloque 05, tras la pausa real 04→05) |
| 5 | Cuaderno de gratitud | `E07_cuaderno_gratitud.webp` | 9:29,02 | «Diciembre también es el último mes del año» (inicio bloque 07, tras la pausa real 06→07) |
| 6 | Pesebre | `E06_pesebre.webp` | 12:04,68 | «Al celebrar el nacimiento de Jesús...» (a mitad del bloque 09, localizado por alineación) |
| 7 | Habitación en silencio | `E05_habitacion_silencio.webp` | 13:03,84 | «Ahora vamos a dejar en manos de Dios...» (inicio bloque 10, tras la pausa real 09→10) |
| 8 | Regreso a la vela | `E01_vela.webp` | 13:39,05 | «Señor, aquí estoy» — oración final |

Cinco de las ocho entradas caen justo al terminar una pausa real ya medida (biblia, teléfono, mesa, cuaderno, habitación y la vuelta a la vela); la del pesebre cae a mitad de una frase del bloque 09, sin pausa cercana, localizada por el carácter exacto en la alineación de ElevenLabs — ahí el cambio visual ocurre con la voz en marcha, sin ningún corte de audio.

Cada fundido cruzado dura 3,0 s, con los offsets calculados por la misma fórmula acumulada del Video 10 (`offset_k = acumulado − F`, `acumulado += dur_k − F`), verificada numéricamente antes de generar nada. Las partículas son una capa independiente, generada una sola vez y superpuesta DESPUÉS de construir toda la cadena de fundidos de fondo — no se interrumpen ni reinician en ninguna de las 7 transiciones.

**Miniatura:** `VIDEO_011_MINIATURA.webp` ("LA LUZ YA VIENE") es la portada de YouTube — **no se insertó en el render**, se sube aparte.

## Estilo visual

- Imagen fija (sin zoom ni paneo) en las 8 tomas — baseline vigente de `canal.json` (`render.presets.noche`, `zoom_total: 0`).
- Partículas blancas, 82, período 24 s — mismo preset nocturno.
- 1920×1080, 30 fps, h264.

## Música

**`touching_moment.mp3`** (Wayne Jones) — siguiente pista en la rotación libre del canal (Video 9 = one_step_closer, Video 10 = alone_with_my_thoughts). Sonoridad medida: −17,0 LUFS (coincide con `canal.json`); ganancia aplicada +6,5 dB. Ducking plano −23 dB bajo voz y en interludios en todo el video — regla del perfil nocturno, sin excepción (la cama no sube en ninguna pausa). La pista se repite en bucle con el cruce de 4 s ya aprobado: 7 vueltas a lo largo de los 835,7 s.

**Cierre:** tras el "Amén" final, un fundido musical **breve** de 4 s hasta el silencio casi total — por instrucción explícita de Orlando, en vez de los 5–10 minutos de música que proponía el plan de voz original. El video se queda en la vela durante ese fundido; no hay fundido visual a negro, el mismo criterio ya usado en los Videos 9 y 10 (lo que se desvanece es la música, no la imagen). Verificado con `volumedetect`: de −27 dB (con música) a −42 dB en los últimos 2 s.

## Duración

830,698594 s de narración real decodificada (0,0475 s menos que el valor de cabecera del mp3, por el desfase típico de codificación/decodificación LAME — no afecta a ningún punto de corte, todos medidos por decodificación real) + 5,0 s de cola para el fundido breve = **835,698594 s**.

## Verificación pedida

| Punto a revisar | Resultado |
|---|---|
| Aparecen las 7 escenas correctas | Verificado por fotograma en cada una de las 8 entradas (fuera del tramo de cruce cuando caía dentro de uno) — todas correctas, en el orden y el instante pedidos. |
| El video se reproduce bien | Decodificación completa sin errores. Estructura MP4 revisada con `lib/mp4.mjs`: `moov` antes que `mdat` (faststart), primer fotograma llave en la muestra 1. |
| El último "Amén" se escucha completo | Mismo archivo de narración ya verificado palabra por palabra antes del montaje, sin ningún recorte adicional en este paso. |

## Resultado

| Campo | Valor |
|---|---|
| Archivo | `video_011_master.mp4` |
| Duración | 835,7 s (13:55,7) |
| SHA-256 | `77f87f2f0f23df7bd21bbe4b5fb0658ed70f9d6271b39be9f7a7df64cae3216c` |
| Resolución / fps | 1920×1080 / 30fps |
| Decodificación | completa, sin errores |
| Tamaño | 73.761.073 bytes (~70 MB) |

## Subtítulos (SRT, aparte — no quemados)

`video_011.srt` — 194 cues. Los offsets de los 10 bloques se anclaron a las pausas reales medidas por `silencedetect` sobre la narración completa (no a duraciones nominales de archivo). Para los 6 bloques con pausas internas corregidas (01, 02, 03, 04, 06, 10), las palabras posteriores al punto de corte se desplazaron por el silencio adicional insertado ahí, calculado comparando la pausa medida en el archivo ya corregido contra el inicio real de la siguiente palabra en la alineación original — no se usaron directamente las cifras ya redondeadas de `estado.json`, se volvió a medir con precisión. 0 solapes entre cues.

## Lo que no se incluyó en esta entrega

Los 3 Shorts del Video 11 no se han preparado todavía — no se pidieron en esta tarea.

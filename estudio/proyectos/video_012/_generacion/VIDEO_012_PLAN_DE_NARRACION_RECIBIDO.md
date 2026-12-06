# Video 12 · Plan de narración y muestra del guion revisado

## Encargo

Trabaja en el repositorio `stitchesfb/primera-landing-page`, rama `claude/animated-videos-oraciones-diarias-66hr1i`. Usa el pipeline existente y `VIDEO_012_LUCAS_2_GUION.md` una vez que Orlando apruebe esa revisión. El Video 11 corresponde a Adviento e Isaías 9. Para Lucas 2, comprueba primero si ya existe un manifiesto de este guion bajo `video_012`. Los archivos TXT del paquete contienen el texto exacto de los bloques de muestra. Si hay audio previo del mismo texto y configuración, compruébalo antes de generar otra vez. El alcance de esta fase es preparar la narración y entregar una muestra de voz sin música cuando Orlando autorice el consumo de esa muestra. El lote completo requiere una autorización posterior.

## Configuración confirmada y estimación

La configuración consultada en `estudio/canal.json` coincide con Decisiones Cerradas. Usar `eleven_v4`, voz El Faraón (`8mBRP99B2Ng2QwsJMFQl`), velocidad `1.00`, estabilidad `0.50`, similitud `0.75` y formato `mp3_44100_128`. Límite del pipeline: 2.000 caracteres por petición. Confirmar los parámetros efectivos antes de cualquier llamada y verificar que no se aplique una voz, modelo ni perfil alternativos.

| Alcance | Bloques | Caracteres del texto a enviar | Créditos estimados |
|---|---|---:|---:|
| Muestra | 01, 11 y 12 | 3,741 | ≈1,648 |
| Audio restante después de aprobar y reutilizar la muestra | 02 a 10 | 14,055 | ≈6,192 |
| Total con reutilización de los originales aprobados | 01 a 12 | 17,796 | ≈7,840 |

Estimación con la medición de v4 del Video 10: 604 créditos por 1.371 caracteres. El lote reciente de Isaías 9 también se facturó alrededor de 0,44 créditos por carácter. Los montos son aproximados y excluyen regeneraciones. Los recuentos incluyen dos saltos LF entre párrafos dentro de cada petición. Si el pipeline normaliza texto o cambia los separadores antes de enviarlo, registrar el recuento efectivo y actualizar la estimación.

El guion revisado tiene 3.145 palabras. A 100–110 palabras por minuto, la locución ocuparía 29–31 minutos, antes de añadir los silencios que hagan falta. La referencia medida del Video 10 es de 775 caracteres por minuto y proyecta unos 23.0 minutos de voz. Medir el ritmo real de la muestra antes de cerrar la duración. La meta de 28–35 minutos es editorial. El perfil nocturno del repositorio declara 35–40 minutos. Si ese valor interviene en la validación, identificar el punto exacto y resolverlo en la configuración de este video.

[Configuración del canal](https://github.com/stitchesfb/primera-landing-page/blob/claude/animated-videos-oraciones-diarias-66hr1i/estudio/canal.json)

## Bloques del guion

Tomar el cuerpo entre ambos separadores Markdown de línea completa. Numerar desde 1 los párrafos separados por líneas en blanco. Excluir encabezados y líneas de edición entre corchetes. Conservar el texto y la puntuación aprobados. El archivo de origen tiene SHA-256 `501f15fe32287fce334bb2ee1a8acd40bcb9d62d607ac04aea33d7a7ba47fa96`.

| Bloque TTS | Párrafos | Contenido | Caracteres |
|---|---|---|---:|
| 01 | 1–5 | Apertura y lectura de Lucas | 1,225 |
| 02 | 6–11 | Aplicación de Lucas y Short 1 | 1,701 |
| 03 | 12–15 | Familia en otro país | 1,625 |
| 04 | 16–19 | Costumbres compartidas y primera oración por el duelo | 1,571 |
| 05 | 20–23 | Duelo y soledad en compañía | 1,085 |
| 06 | 24–28 | Gratitud y Short 2 | 1,545 |
| 07 | 29–33 | Gratitud cotidiana y la paz anunciada | 1,614 |
| 08 | 34–38 | Intercesión y noticia para todos | 1,820 |
| 09 | 39–43 | Lo que dejamos para mañana | 1,707 |
| 10 | 44–47 | La conversación pendiente | 1,387 |
| 11 | 48–52 | Preparación para descansar y Salmo 4:8 | 1,280 |
| 12 | 53–64 | Short 3 y oración final | 1,236 |

### Pausas y fragmentos

Pausas previstas por párrafo de salida: 2 → 5 s | 5 → 6 s | 11 → 6 s | 21 → 8 s | 26 → 5 s | 31 → 8 s | 37 → 8 s | 41 → 5 s | 51 → 8 s | 52 → 7 s | 54 → 6 s | 60 → 6 s. Son objetivos de silencio total en cada límite, incluida la respiración o pausa natural. Confirmar primero la posición y la duración de la pausa existente. Si requiere más espacio, insertar solo lo necesario en el centro de un silencio confirmado. Los 78 segundos son la suma de objetivos, parte de los cuales puede venir ya en el audio. Dejar que se oiga completo el «Amén» final y conservar su pausa natural.

- Short 1: párrafos 10–11, ambos inclusive.
- Short 2: párrafos 25–26, ambos inclusive.
- Short 3: párrafos 53–54, ambos inclusive.

## Qué debe incluir la muestra

1. Generar una vez los bloques completos 01, 11 y 12 cuando la prueba esté autorizada. Conservar los tres originales para reutilizarlos después de la aprobación.
2. Entregar el bloque 01 para escuchar la apertura, la pronunciación de Lucas y la transición a la lectura. Preparar un segundo extracto con el final del bloque 11 seguido del 12, con el Salmo 4:8, la pausa hacia el Short 3 y el cierre sereno. Identificar el punto de unión 11–12. Mantener la pausa del apartado anterior y escuchar el empalme exportado antes de entregarlo.
3. Informar caracteres enviados, créditos observados, duración de cada original y de los extractos de escucha. Estimar la duración del largo con esos datos y con las pausas efectivamente añadidas.
4. Guardar cada original inmutable y actualizar el manifiesto después de cada bloque. Registrar texto o referencia exacta al texto, hash, voz, modelo, ajustes, duración, identificador de generación si está disponible, archivo y estado de revisión. Si se interrumpe el proceso, reanudar desde el manifiesto. Entregar las rutas de las dos muestras y detenerse para revisión.

En la escucha, verificar ritmo desde la primera frase, la lectura bíblica, continuidad de timbre, palabras completas a ambos lados de las pausas y el «Amén» completo. La música, los visuales y el render pertenecen a la fase posterior a la aprobación de la narración completa sin música.

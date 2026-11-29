# Video 11 — Plan de bloques TTS y muestra (Adviento, Isaías 9)

**Estado:** lote completo (02–08) generado, narración completa de los 10 bloques ensamblada y entregada sin música. **Pendiente de revisión de Orlando antes del montaje audiovisual.**
**Fecha:** 2026-11-29
**Guion fuente:** `VIDEO_011_ADVIENTO_ISAIAS_9_GUION_ORIGINAL.md` (tal como se subió) + sustitución del bloque 10 pedida en el mismo mensaje, aplicada en `VIDEO_011_ADVIENTO_ISAIAS_9_GUION_REV01.md`.

---

## 0. Aclaración sobre "reutilizar bloques antiguos"

El plan de voz recibido asumía que podían existir, en el repositorio, bloques ya generados de una versión anterior de este guion ("los antiguos bloques 05 y 06"). **Se verificó y no existe ningún directorio `estudio/proyectos/video_011/` previo en el repositorio** — ni manifiesto, ni audios, ni alineaciones de ningún trabajo anterior sobre este video. No hay nada que reutilizar. Esta tarea generó los 3 bloques de la muestra (01, 09, 10) completos desde cero, tal como el propio plan anticipaba como alternativa ("si generas los tres desde cero, la estimación es de 1.277 créditos").

## 1. Verificación del guion y el conteo de caracteres

Se extrajo el texto narrado (entre el encabezado de la sección 1 y "## Texto para YouTube", excluyendo encabezados `##`, marcadores entre corchetes y pausas) y se recalculó de forma independiente:

- **38 párrafos narrados** en el guion original — coincide con el rango 1–38 del plan recibido.
- **Caracteres por bloque (01–09), verificados uno por uno contra la tabla de Orlando: coinciden exactamente los 9.** Bloque 01 = 1.371; 02 = 1.139; 03 = 1.159; 04 = 1.421; 05 = 1.275; 06 = 1.120; 07 = 1.092; 08 = 766; 09 = 1.008. Total bloques 01–09: **10.351 caracteres**.
- **Bloque 10 nuevo** (texto de sustitución, párrafos 32–35): **520 caracteres**, verificado carácter por carácter — coincide exactamente con lo declarado.
- **Total del guion: 10.351 + 520 = 10.871 caracteres**, igual a la cifra confirmada por Orlando tras la sustitución.

No se encontró ninguna discrepancia entre el conteo propio y el de Orlando — el guion llega con las cuentas ya correctas.

## 2. Muestra generada (bloques 01, 09 y 10)

Configuración usada — **ya es la predeterminada de `canal.json`, no una excepción**: `eleven_v4`, voz El Faraón (`8mBRP99B2Ng2QwsJMFQl`), `stability 0.5`, `similarity_boost 0.75`, `speed 1`, `mp3_44100_128`.

| Bloque | Caracteres | Texto alineado idéntico al enviado |
|---|---:|---|
| 01 (apertura + lectura de Isaías) | 1.371 | sí |
| 09 | 1.008 | sí |
| 10 (nuevo cierre) | 520 | sí |

**Consumo real medido por el contador de suscripción (antes/después, estable): 603 créditos para 2.899 caracteres (0,2080 créditos/carácter).**

⚠️ **Dato a señalar sin interpretar de más:** esta tarifa real (0,208/carácter) es notablemente más baja que la observada de forma consistente en el Video 10 (0,42–0,44/carácter en varias mediciones independientes). No tengo una explicación verificable para la diferencia (podría ser un cambio de tarifa de la cuenta, una medida distinta de facturación, o simple variación) — se reporta el dato real medido, sin asumir que se repetirá igual en el lote completo. El presupuesto del lote completo seguirá usando la tarifa oficial publicada (1/carácter) como techo, más la referencia histórica de este video (0,208) y la del Video 10 (0,44) como contexto, hasta medir el lote real.

### Corrección de las pausas internas (medir primero, completar después — igual método que el Video 10)

El bloque 01 tiene dos pausas internas (tras los párrafos 2 y 3) y el bloque 10 nuevo tiene dos pausas internas (tras los párrafos 33 y 34, en la numeración nueva). Para las cuatro: se ubicó por alineación el punto donde termina la voz real y empieza la siguiente, se midió con `silencedetect` fino (hasta -40dB/0,03s) el silencio natural que dejó el modelo, y se cortó en el **centro** de ese silencio natural (nunca en su borde) para insertar ahí solo el silencio adicional que faltaba hasta el objetivo — dejando siempre margen real a ambos lados de las palabras.

| Pausa | Ubicación | Objetivo | Silencio natural del modelo | Medido en el resultado |
|---|---|---:|---:|---:|
| Tras párrafo 2 | Bloque 01 | 3 s | 1,033 s | 3,049 s |
| Tras párrafo 3 | Bloque 01 | 6 s | 0,614 s | 5,939 s |
| Tras párrafo 33 | Bloque 10 | 5 s | 0,602 s | 5,050 s |
| Tras párrafo 34 | Bloque 10 | 6 s | 0,672 s | 5,957 s |

Todas dentro de ±0,06s del objetivo.

### Unión real bloque 09 → bloque 10 (pausa de 6s, "31 → 6s")

Silencio natural ya presente en la cola de 09 y el inicio de 10: 0,341s. Se añadió la diferencia (5,659s) para llegar a 6,0s — medido en el resultado: **5,967s**.

### Verificación del último "Amén"

Confirmado por alineación que el bloque 10 termina en "...acompáñame mientras descanso. Amén." — el archivo entregado no recorta nada después; se revisó con `silencedetect` fino que no hay ningún corte abrupto en los últimos segundos.

## 3. Entregado

| Archivo | Contenido | Duración |
|---|---|---:|
| `muestra/video_011_muestra_apertura_isaias.mp3` | Bloque 01 completo (apertura + lectura de Isaías 9:2 y 9:6), con sus 2 pausas internas corregidas | 100,702 s |
| `muestra/video_011_muestra_union_09_10_cierre.mp3` | Bloque 09 + pausa real (6s) + bloque 10 nuevo (con sus 2 pausas internas corregidas) — cierre completo con el último Amén | 118,883 s |

Sin música en ninguno de los dos, tal como se pidió.

## 4. Presupuesto del lote completo (pendiente de autorización)

| Caracteres totales | Tarifa | Créditos estimados |
|---|---:|---:|
| 10.871 | 1/carácter (tarifa oficial) | ≈ 10.871 |
| 10.871 | 0,44/carácter (referencia Video 10) | ≈ 4.783 |
| 10.871 | 0,208/carácter (referencia de esta muestra) | ≈ 2.261 |

La cifra de **4.789 créditos** que Orlando estimó usa la referencia del Video 10 (0,44/carácter) — coincide con la fila intermedia de arriba. El consumo real del lote se medirá igual que la muestra cuando se autorice.

## 5. Lote completo (bloques 02–08), generado

Configuración idéntica a la muestra (El Faraón, `eleven_v4`, 0.5/0.75/1, `mp3_44100_128`). Texto alineado idéntico al enviado en los 7 bloques.

**Consumo real medido (contador de suscripción): 3.507 créditos para 7.972 caracteres (0,4399/carácter).** Esto confirma que la tarifa baja de la muestra (0,208/carácter) fue una anomalía aislada: este lote volvió a la tarifa ya conocida del Video 10 (~0,44/carácter).

**Consumo total del Video 11 hasta ahora: 603 (muestra) + 3.507 (lote) = 4.110 créditos, para 10.871 caracteres.**

## 6. Mapa de pausas verificado contra el guion REV01

Se revisó cada frontera entre bloques contra los marcadores `[Pausa de N segundos]` del guion para distinguir pausas reales de simples continuaciones:

| Frontera | Tipo | Objetivo | Silencio natural medido | Silencio insertado | Resultado medido |
|---|---|---:|---:|---:|---:|
| 01→02 | continuación (sin marcador) | — | — | — | concatenación directa |
| 02→03 | continuación (sin marcador) | — | — | — | concatenación directa |
| 03→04 | real | 8 s | 0,187 s | 7,813 s | 8,01 s |
| 04→05 | real | 8 s | 0,247 s | 7,753 s | 7,968 s |
| 05→06 | continuación (sin marcador) | — | — | — | concatenación directa |
| 06→07 | real | 8 s | 0,231 s | 7,769 s | 7,99 s |
| 07→08 | real | 6 s | 0,235 s | 5,765 s | 6,04 s |
| 08→09 | real | 8 s | 0,176 s | 7,824 s | 7,971 s |
| 09→10 | real | 6 s | 0,341 s | 5,659 s | 5,967 s (de la muestra, reutilizada) |

Además se encontraron y corrigieron 4 pausas internas no corregidas en el lote nuevo (mismo método: medir el silencio natural, cortar en su centro, insertar solo lo que falta):

| Pausa | Ubicación | Objetivo | Silencio natural | Resultado medido |
|---|---|---:|---:|---:|
| Tras párrafo 6 | Bloque 02 | 4 s | 1,075 s | 3,974 s |
| Tras párrafo 10 | Bloque 03 | 5 s | 1,173 s | 4,978 s |
| Tras párrafo 15 | Bloque 04 | 5 s | 1,148 s | 4,959 s |
| Tras párrafo 21 | Bloque 06 | 6 s | 0,716 s | 5,945 s |

Los bloques 05, 07, 08 y 09 se verificaron limpios (sin marcador `[Pausa]` interno dentro de su rango de párrafos) — no requirieron corrección.

## 7. Narración completa ensamblada (10 bloques, sin música)

| Archivo | Duración | SHA-256 |
|---|---:|---|
| `montaje/video_011_narracion_completa_sin_musica.mp3` | 830,746122 s (13:50,7) | `9f8f5af98a3ea03f16e558f9e43de51a67163724e105e524adea23b81a8a1e1d` |

Verificación: decodificación completa sin errores. Las 14 pausas (6 internas + 8 reales entre bloques, incluida la unión 09→10 de la muestra) se confirmaron por `silencedetect` en el archivo final, todas dentro de tolerancia. El último «Amén» (bloque 10) se verificó completo, con una cola natural de silencio de unos 0,18 s, sin corte abrupto.

## 8. Montaje posterior (pendiente, pedido para después de esta revisión)

Por instrucción de Orlando: vela encendida en la apertura y la lectura de Isaías; corte al teléfono en «Mientras esperamos una respuesta»; corte a la mesa familiar en «Por la familia en estas semanas»; vuelta a la vela en «Descansar en el cuidado de Dios»; fundidos suaves entre escenas; fundido musical breve tras el último «Amén» (en vez de 5–10 minutos de música). Perfil nocturno del canal, partículas suaves. Pendiente también: los 3 Shorts.

---

**Me detengo aquí.** Falta que Orlando escuche la narración completa sin música antes de iniciar el montaje audiovisual.

# Video 12 — Plan de bloques TTS y muestra (Lucas 2, "¿Te sientes solo en estas fiestas?")

**Estado:** muestra generada y entregada para revisión de Orlando. **No se ha generado el lote completo.**
**Fecha:** 2026-12-06
**Guion fuente:** `VIDEO_012_LUCAS_2_GUION.md` (SHA-256 `501f15fe32287fce334bb2ee1a8acd40bcb9d62d607ac04aea33d7a7ba47fa96`, verificado contra el declarado en el plan recibido).

---

## 0. Proyecto previo

Se verificó y **no existe ningún directorio `estudio/proyectos/video_012/` previo** en el repositorio — ni manifiesto, ni audios, ni alineaciones. No había nada que reutilizar; esta tarea generó los 3 bloques de la muestra (01, 11, 12) completos desde cero.

## 1. Verificación del guion y el conteo de caracteres

Se extrajo el texto narrado (entre el separador `---` inicial y `## Marcadores para la edición`, excluyendo encabezados `##`, marcadores entre corchetes y pausas) y se recalculó de forma independiente:

- **64 párrafos narrados**, coincide con el rango 1–64 del plan recibido.
- **Caracteres por bloque (01–12), verificados uno por uno contra la tabla del plan: coinciden EXACTAMENTE los 12.** Total: **17.796 caracteres**, igual a la cifra del plan recibido.
- Los 3 archivos TXT de muestra (`bloque_01.txt`, `bloque_11.txt`, `bloque_12.txt`) se compararon carácter por carácter contra esta misma extracción: **idénticos**.

No se encontró ninguna discrepancia — el guion y el plan llegan con las cuentas ya correctas.

## 2. Muestra generada (bloques 01, 11 y 12)

Configuración usada, confirmada contra `canal.json` antes de generar: `eleven_v4`, voz El Faraón (`8mBRP99B2Ng2QwsJMFQl`), `stability 0.5`, `similarity_boost 0.75`, `speed 1`, `mp3_44100_128`.

| Bloque | Párrafos | Caracteres | Texto alineado idéntico al enviado |
|---|---|---:|---|
| 01 (apertura + lectura de Lucas) | 1–5 | 1.225 | sí |
| 11 (preparación + Salmo 4:8) | 48–52 | 1.280 | sí |
| 12 (Short 3 + cierre) | 53–64 | 1.236 | sí |

**Consumo real medido por el contador de suscripción (antes/después, estable): 539 créditos para 3.741 caracteres (0,1441 créditos/carácter).**

⚠️ **Dato a señalar sin interpretar de más:** esta tarifa real (0,144/carácter) es notablemente más baja que la referencia de 0,44/carácter que usó el plan recibido (basada en el Video 10) para estimar el lote completo. Ya se vio una variación parecida en la muestra del Video 11 (0,208/carácter), y ahí el lote completo terminó midiendo 0,44/carácter — no hay forma de anticipar si este video seguirá ese mismo patrón o no. El presupuesto del lote completo debe tratarse como una estimación hasta medir el lote real.

### Corrección de las pausas internas (medir primero, completar después — mismo método que los Videos 10 y 11)

Para cada una de las 5 pausas que caen dentro de estos 3 bloques: se ubicó por alineación el punto donde termina la voz real y empieza la siguiente, se midió con `silencedetect` fino (hasta -40dB/0,03s) el silencio natural que dejó el modelo, y se cortó en el **centro** de ese silencio natural (nunca en su borde) para insertar ahí solo el silencio adicional que faltaba hasta el objetivo.

| Pausa | Ubicación | Objetivo | Silencio natural del modelo | Medido en el resultado |
|---|---|---:|---:|---:|
| Tras párrafo 2 | Bloque 01 (interna) | 5 s | 1,013 s | 4,962 s |
| Tras párrafo 51 | Bloque 11 (interna) | 8 s | 0,745 s | 7,946 s |
| Tras párrafo 52 | Frontera real 11→12 | 7 s | 0,892 s | 7,013 s |
| Tras párrafo 54 | Bloque 12 (interna, cierre del Short 3) | 6 s | 1,050 s | 6,050 s |
| Tras párrafo 60 | Bloque 12 (interna) | 6 s | 0,647 s | 5,966 s |

Las 5 quedaron dentro de ±0,09s del objetivo.

### Verificación del "Amén" final

Confirmado por alineación que el bloque 12 termina en "...En el nombre de Jesús.\n\nAmén." — verificado con `silencedetect` fino que no hay ningún corte abrupto en los últimos segundos, con una cola de silencio natural tras la última sílaba.

## 3. Ritmo medido y estimación de la duración del largo

Duración de voz pura de los 3 bloques (duración del bloque menos el silencio adicional insertado en cada uno): **271,052 s para 3.741 caracteres → 828,11 caracteres/minuto.**

Proyectando ese ritmo sobre el guion completo (17.796 caracteres):

| Cálculo | Resultado |
|---|---:|
| Minutos de voz estimados | 21,49 min |
| Minutos con las pausas (+78s de objetivos de pausa) | **≈22,79 min** |

⚠️ **Señalado explícitamente para Orlando:** con el ritmo medido en esta muestra, la estimación queda **por debajo** del objetivo editorial de 28–35 minutos que declara el propio guion, y también por debajo del rango de 35–40 minutos que describe el perfil nocturno del canal. No se alargó nada por iniciativa propia — queda pendiente de decisión de Orlando (podría deberse a que el guion es más corto de lo previsto, a que el ritmo de esta voz es más rápido que la referencia usada para estimar, o a ambas cosas).

## 4. Entregado

| Archivo | Contenido | Duración |
|---|---|---:|
| `muestra_entregable/video_012_muestra_apertura.mp3` | Bloque 01 completo (apertura + lectura de Lucas 2:8–14), con su pausa interna corregida | 92,447 s |
| `muestra_entregable/video_012_muestra_union_11_12_cierre.mp3` | Bloque 11 completo (con su pausa interna corregida) + pausa real de 7s + bloque 12 completo (Salmo 4:8, Short 3 y cierre, con sus 2 pausas internas corregidas) | 206,237 s |

Sin música en ninguno de los dos, tal como se pidió.

## 5. Presupuesto del lote completo (pendiente de autorización)

| Caracteres totales | Tarifa | Créditos estimados |
|---|---:|---:|
| 17.796 | 1/carácter (tarifa oficial) | ≈ 17.796 |
| 17.796 | 0,44/carácter (referencia del plan recibido) | ≈ 7.830 |
| 17.796 | 0,144/carácter (referencia de esta muestra) | ≈ 2.563 |

El consumo real del lote (bloques 02–10, 14.055 caracteres) se medirá igual que la muestra cuando se autorice.

---

**Me detengo aquí.** Falta que Orlando escuche la muestra, decida sobre la duración estimada, y autorice el lote completo (bloques 02–10).

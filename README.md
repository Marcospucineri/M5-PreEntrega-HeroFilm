# Spot Sismat — README de producción

**Archivo:** `Spot_Sismat_Final.mp4`
**Pieza:** Spot vertical para redes (Reel / Stories)
**Marca:** Sismat — sismat.com.ar
**Fecha de render:** 25/06/2026

---

## 1. Resumen

Spot publicitario vertical de **17,25 s** con estructura narrativa **PAS** (Problema → Agitación → Solución). Combina **clips de personaje generados con IA**, **grabación real de la plataforma Sismat** y una **placa de cierre** con el logo. La voz en off y la música salieron de los assets de audio del proyecto (Módulo 4) y toda la capa visual respeta el manual de marca (Módulo 3).

Punto clave de honestidad técnica: **no se usaron Luma ni Runway en esta pieza.** Los clips de personaje se generaron íntegramente con **Kling 2.5**, y los planos de pantalla son **screen recording real del producto**, no material generado.

---

## 2. Ficha técnica del archivo

| Parámetro | Valor |
|---|---|
| Resolución | 1080 × 1920 (vertical 9:16) |
| Duración | 17,25 s |
| Frame rate | 24 fps |
| Códec de video | H.264 (AVC) |
| Audio | AAC estéreo, 48 kHz |
| Peso | ~28 MB |

---

## 3. Estructura narrativa y escenas

Cada escena indica su **origen** (IA / real / placa) para que quede trazable de dónde salió cada plano.

| # | Tiempo (aprox.) | Plano | Subtítulo en pantalla | Origen | Fase PAS |
|---|---|---|---|---|---|
| 1 | 0 – 2 s | Arquitecto en estudio en penumbra, calculadora y papeles, trabajando tarde | "Presupuestar una obra" | **Kling 2.5** (IA) | Problema |
| 2 | 2 – 4 s | Primer plano de manos escribiendo y tachando sobre una planilla en papel | "no debería llevarte horas." | **Kling 2.5** (IA) | Agitación |
| 3 | 4 – 6 s | Arquitecto frente a la notebook, perfil, ya operando | "Con Sismat podés computar tareas" | **Kling 2.5** (IA) | Transición a Solución |
| 4 | 6 – 11 s | Interfaz real de Sismat: listado de rubros, checkboxes, subtotales (Materiales / Mano de obra / Total) | "calcular materiales y mano de obra" | **Grabación real de la plataforma** | Solución |
| 5 | 11 – 14,5 s | Arquitecto en estudio iluminado y ordenado, expresión resuelta | "Menos planillas, más claridad para decidir" | **Kling 2.5** (IA) | Resolución |
| 6 | 14,5 – 17,25 s | Placa de cierre con logotipo Sismat | — | **Placa diseñada / Magnific** | Cierre de marca |

**Lectura dramatúrgica:** la iluminación va de oscura (problema) a clara (solución), reforzando el contraste "caos manual → claridad con Sismat" sin caer en alarmismo. El total $759.432 que aparece en la escena 4 es dato de pantalla real del producto, no un número de marketing.

---

## 4. Generación de video — qué herramienta por escena

- **Escenas 1, 2, 3 y 5 (personaje):** generadas con **Kling 2.5**.
  - Restricción de la herramienta aprovechada a favor: Kling 2.5 acepta únicamente `keyframes.start` (sin frame final). Cada clip se ancló a un **keyframe inicial pre-generado** para forzar la **consistencia del personaje** a lo largo del spot.
  - El personaje es el asset de biblioteca **"Sismat_Arquitecto_Martin"** (ID 1962349), reutilizado como ancla en cada plano para que sea visualmente el mismo arquitecto en todas las tomas.
- **Escena 4 (plataforma):** **grabación real de pantalla** de Sismat. No es IA. Esto es deliberado y alineado al manual: el estilo fotográfico de marca prioriza "pantallas o usos reales de la plataforma".
- **Escena 6 (cierre):** placa con el logotipo, gestionada vía Magnific (ver punto 5).

> Aclaración: **Luma y Runway no formaron parte de este pipeline.** Si en una versión futura se incorporan, conviene documentarlo escena por escena en esta misma tabla.

---

## 5. Integración por MCP a Magnific

La generación y el hosting de imágenes se hicieron **integrándome por MCP a Magnific** (`mcp.magnific.com`), que actuó como capa de assets visuales del spot:

- **Keyframes de anclaje:** los frames iniciales que alimentaron cada clip de Kling 2.5 se generaron/hostearon vía Magnific, garantizando consistencia de personaje y encuadre.
- **Consistencia de marca del personaje:** el asset "Sismat_Arquitecto_Martin" se mantuvo estable entre planos para no romper la identidad visual entre escenas.
- **Placa de cierre:** los assets del end card se trabajaron también vía Magnific, partiendo del **logo extraído de una referencia** (nunca regenerado desde cero, para no deformar la marca).

---

## 6. Integración del manual visual (Módulo 3)

El manual de marca se aplicó como fuente de verdad en toda la pieza:

- **Logo:** en la placa de cierre se usa el **logotipo completo** (uso principal del manual), versión original (símbolo azul + texto negro) sobre fondo claro, sin deformar, rotar, recolorear ni agregar efectos. Cumple la regla de contraste del manual (versión original sobre fondo claro).
- **Paleta:** azul primario `#3759E1`, azul oscuro secundario `#10226B`, naranja de acento `#F29040` (solo para destacar), reservada según jerarquía del manual.
- **Tipografía:** **Archivo** para los textos de marca (placa y end card), respetando la familia oficial.
- **Estilo fotográfico:** planos técnicos, sobrios y reales — escritorio de estudio, planos, materiales, papeles de obra y pantalla real del producto. Sin stock genérico ni imágenes "alegres" fuera de contexto.
- **Voz verbal:** subtítulos en **voseo rioplatense** ("podés", "no debería llevarte"), tono sereno frente a la inflación, sin promesas garantizadas.

---

## 7. Audio y voz (Módulo 4)

Los assets de audio salieron de la base de conocimiento del proyecto y se generaron con **ElevenLabs**:

- **Voz en off:** ElevenLabs (`eleven_v3`), **voice ID 166 (Martina Rossi)**, español rioplatense. Dominio leído fonéticamente ("sismat punto com punto ar") para evitar deletreo.
- **Música:** pista instrumental de ~17 s (ElevenLabs music v2), acompañamiento sobrio, sin tapar la locución.

---

## 8. Datos de marca verificados usados

Solo se usaron cifras reales del contexto del proyecto (sin inflar):

- 10.974 usuarios · 23.088 presupuestos generados
- 400+ tareas · 1.300+ costos de materiales actualizados mensualmente
- Convenios con CAPBA D9 y CPAU · desde 2015

*(En este spot no se sobreimprimieron cifras; el total visible en la escena 4 es dato real de la propia plataforma.)*

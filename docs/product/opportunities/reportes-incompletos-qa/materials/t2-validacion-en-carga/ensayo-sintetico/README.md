---
source: synthetic
purpose: ensayo de T2 (validacion-en-carga) de punta a punta, antes de correrlo con la extracción real
created: 2026-12-21
---

# Ensayo sintético de T2: validacion-en-carga

**Todo lo que está en esta carpeta es inventado.** La extracción, las agencias, los
motivos y las dos clasificadoras son simulados. Sirve para probar el pedido de
extracción, la clave, la planilla y la lectura del resultado, y para encontrar huecos
antes de la corrida real. No es evidencia: no pasa T2 a `passed` ni a `failed` y no
anota la creencia #13.

## Qué hay

| Archivo | Qué es | Paso de T2 |
|---|---|---|
| [extraccion-sintetica.csv](extraccion-sintetica.csv) | Lo que mandaría tech: 412 devoluciones de 5 agencias en 3 olas, con los campos del pedido de extracción | extracción |
| [planilla-clasificacion.csv](planilla-clasificacion.csv) | La muestra aleatoria de 300, con la categoría de cada clasificadora, la final y si el shopper tenía el original | clasificación |
| [resultado.md](resultado.md) | Las cuentas de `lectura-resultado.md`, la lectura y qué corregir antes de la corrida real | resultado |

## Cómo se armó

- **Mínimos de audio inventados:** salón 15 min, test drive 30, taller 20 y competencia 15. Una agencia (AG-04) no tiene mínimos configurados.
- **Motivos:** el texto imita lo que contaron Luciana y Daniela (audio cortado, fotos sin fecha por WhatsApp, fotos de otra fecha), más motivos que no son por datos faltantes. A propósito se incluyen motivos ambiguos: "Audio cortado" sin duración, "Falta la foto de X", fotos de una visita que pasó la medianoche y devoluciones con más de un motivo.
- **Clasificadoras:** las dos aciertan casi siempre en los motivos claros. En los ambiguos, cada una se inclina hacia un lado distinto.
- **Qué pasó después:** sale de probabilidades inventadas por tipo de faltante. Por ejemplo, el shopper conserva el original con menos frecuencia en las fotos que pasaron por WhatsApp.

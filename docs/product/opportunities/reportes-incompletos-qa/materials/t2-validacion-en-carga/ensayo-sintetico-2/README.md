---
source: synthetic
purpose: segundo ensayo de T2 (validacion-en-carga), con la clave, la planilla y la lectura revisadas
created: 2026-12-21
---

# Segundo ensayo sintético de T2: validacion-en-carga

**Todo lo que está en esta carpeta es inventado.** Tech no mandó ninguna extracción. Las
agencias, los motivos y las dos clasificadoras son simulados. No es evidencia: no pasa
T2 a `passed` ni a `failed` y no anota la creencia #13.

## Qué cambia respecto del [primer ensayo](../ensayo-sintetico/)

Este ensayo usa los materiales revisados el 2026-12-21:
- la extracción trae el horario de la visita, la fecha de las fotos y el mínimo de audio
  de cada agencia y tipo de visita;
- la PM marca los motivos ambiguos antes de clasificar, y el acuerdo se mide también
  sobre ellos;
- en los ambiguos, las clasificadoras abren el reporte o el formulario;
- sin mínimo, un audio corto no cuenta como detectable;
- "devuelto de nuevo por otro motivo" cuenta como que el shopper tenía el original.

Son 6 agencias distintas de las del primer ensayo (AG-11 a AG-16). Tres no tienen
mínimo en algún tipo de visita, y AG-14 no tiene ninguno.

## Qué hay

| Archivo | Qué es |
|---|---|
| [extraccion-sintetica.csv](extraccion-sintetica.csv) | Lo que mandaría tech, según el pedido de extracción revisado: 440 devoluciones |
| [planilla-clasificacion.csv](planilla-clasificacion.csv) | La muestra de 300, con la planilla revisada |
| [resultado.md](resultado.md) | Las cuentas según la lectura revisada |

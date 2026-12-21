---
source: synthetic
purpose: segundo ensayo de T1 (guia-chequeo-campo), sobre el diseño revisado después del primer ensayo
created: 2026-12-21
---

# Segundo ensayo sintético de T1: guia-chequeo-campo

**Todo lo que está en esta carpeta es inventado.** Las agencias, las personas, las
frases y las fechas son ficticias. No es evidencia: no pasa T1 a `passed` ni a
`failed`, no decide A3 y no anota la creencia #12.

## Por qué un segundo ensayo

El [primer ensayo](../ensayo-sintetico/) corrió sobre la versión anterior de T1. Después
de ese ensayo, el diseño cambió en `solution-tests.md`:
- el compromiso que cuenta incluye **chequear cada reporte dentro de las 24 horas de
  cargado**, y un compromiso con otra frecuencia queda "parcial" y no cuenta;
- se pide que la persona de campo que hará el chequeo esté en la conversación;
- la planilla registra la frecuencia ofrecida, si esa persona estuvo, la fecha de la
  confirmación aunque llegue tarde, los mínimos de audio y el tiempo de campo.

Este ensayo prueba la regla nueva. Los materiales de la conversación (guía, guion,
mensajes) **todavía no se rearmaron** con `/build-solution-test`: el ensayo usa los
campos del diseño directamente.

## Qué hay

| Archivo | Qué es |
|---|---|
| [planilla-registro.md](planilla-registro.md) | Una ficha por agencia contactada, con los campos del diseño revisado y la lectura del resultado |
| [notas-conversaciones.md](notas-conversaciones.md) | Notas de cada conversación y de cada confirmación, con frases textuales inventadas |

El análisis que cruza este ensayo con el de T2 está en
[../../analisis-cruzado-ensayos.md](../../analisis-cruzado-ensayos.md).

## Cómo se armó

- Son 9 agencias distintas de las del primer ensayo, para no arrastrar sus resultados.
  Una tiene chequeo y queda excluida; conversan 8.
- **Los casos se eligieron para tocar los bordes de la regla:** una persona de campo
  que no estuvo, dos compromisos parciales, una confirmación tarde, un "no" por falta
  de herramienta y un "no" de una agencia que no siente el problema. Las proporciones
  no dicen nada sobre cómo va a salir la corrida real.

## Calendario del ensayo

- Conversaciones: del lunes 11 al viernes 15 de enero de 2027.
- Confirmaciones por escrito: hasta 5 días hábiles después de cada conversación.

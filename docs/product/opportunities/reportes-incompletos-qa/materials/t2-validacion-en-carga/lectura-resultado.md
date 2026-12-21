# Cómo leer el resultado: T2 validacion-en-carga

Planilla: `planilla-clasificacion.csv`. Provenance: real (datos de la plataforma).
- `categoria_clasificadora_1` y `categoria_clasificadora_2`: D, N, X o S.
- `categoria_final`: la categoría en la que coinciden las dos; si no coinciden,
  la que acordaron después de revisar juntas.
- `ambiguo`: sí o no. Lo completa la PM antes de la clasificación, según la clave.
- `tipo_faltante`: solo en filas D: audio, foto sin fecha, foto con otra fecha o
  fotos faltantes por cantidad.
- `tenia_original`: solo en filas D, con sí, no o sin dato, según el paso 2 de la
  clave ("devuelto de nuevo por otro motivo" cuenta como sí).

*Revisada el 2026-12-21 después del ensayo sintético
([ensayo-sintetico/resultado.md](ensayo-sintetico/resultado.md)).*

## 1. Armar la muestra
- Si hay más de 300 devoluciones: numerar las filas, ordenarlas al azar
  (=ALEATORIO() en una columna y ordenar) y tomar las primeras 300.
- Controlar que haya al menos 4 agencias. Si no hay: `inconclusive`.

## 2. Acuerdo entre clasificadoras
- Acuerdo total = filas con la misma categoría (D, N, X o S) / total de filas.
- Acuerdo en ambiguos = lo mismo, solo en las filas con `ambiguo` = sí.
- **Las dos tienen que llegar al 80%.** Si alguna no llega: ajustar la clave una vez,
  anotar qué cambió y reclasificar (todas las filas, o solo las ambiguas si el total
  ya llegaba). Si sigue por debajo del 80%: `inconclusive`.
- Desacuerdos que quedan: las dos clasificadoras revisan juntas la fila con la clave
  y anotan en `notas` qué regla de la clave decidió.

## 3. Señal (a)
- Base = filas D + filas N (devoluciones por datos faltantes; sin X ni S),
  como dice la creencia #13. Lectura acordada con la PM el 2026-12-21.
- Si la base tiene menos de 150 filas: `inconclusive`.
- (a) = D / (D + N). Umbral: al menos el 60%.
- Datos informativos, no deciden:
  - D / total de filas sin S;
  - (a) por reporte: tomando solo la primera devolución de cada reporte;
  - (a) por separado para agencias con y sin mínimo de audio configurado (sin mínimo
    = `min_audio_configurado` vacío en el tipo de visita de la fila). Mide cuánto de
    la cobertura de A1 depende de la creencia #16;
  - (a) con los ambiguos resueltos como los clasificó cada clasificadora por su cuenta,
    para ver cuánto depende el resultado de esas filas.

## 4. Señal (b)
- Base = filas D con tenia_original "sí" o "no" (sin "sin dato").
- (b) = "sí" / base. Umbral: más del 50%.
- Datos informativos, no deciden:
  - (b) por `tipo_faltante`. Sirve para la spec: dónde alcanza con bloquear al
    enviar y dónde haría falta avisar al grabar o al sacar la foto;
  - cuántas filas "sí" son "devuelto de nuevo por otro motivo", y (b) si se
    excluyeran.

## 5. Resultado (regla del diseño, sin cambios)
| (a) | (b) | Resultado | Decisión |
|---|---|---|---|
| ≥ 60% | > 50% | `passed` | continue → usability-test con 5 shoppers |
| ≥ 60% | ≤ 50% | `failed` | change → versión que avisa al grabar o al sacar la foto, con su propio test |
| < 60% | cualquiera | `failed` | discard → se reabre A4 (`ciclo-devolucion`) |

Registrar también: n total, n por categoría, n excluidas (S y sin dato),
cantidad de agencias, cuántas agencias no tienen mínimo de audio, el acuerdo total,
el acuerdo en ambiguos y la cantidad de devoluciones repetidas del mismo reporte.

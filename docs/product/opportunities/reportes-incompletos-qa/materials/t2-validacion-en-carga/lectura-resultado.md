# Cómo leer el resultado: T2 validacion-en-carga

Planilla: `planilla-clasificacion.csv`. Provenance: real (datos de la plataforma).
- `categoria_clasificadora_1` y `categoria_clasificadora_2`: D, N, X o S.
- `categoria_final`: la categoría en la que coinciden las dos; si no coinciden,
  la que acordaron después de revisar juntas.
- `tenia_original`: solo en filas D, con sí, no o sin dato.

## 1. Armar la muestra
- Si hay más de 300 devoluciones: numerar las filas, ordenarlas al azar
  (=ALEATORIO() en una columna y ordenar) y tomar las primeras 300.
- Controlar que haya al menos 4 agencias. Si no hay: `inconclusive`.

## 2. Acuerdo entre clasificadoras
- Acuerdo = filas con la misma categoría (D, N, X o S) / total de filas.
- Si es menor al 80%: ajustar la clave una vez, anotar qué cambió y reclasificar.
  Si sigue por debajo del 80%: `inconclusive`.

## 3. Señal (a)
- Base = filas D + filas N (devoluciones por datos faltantes; sin X ni S),
  como dice la creencia #13. Lectura acordada con la PM el 2026-12-21.
- Si la base tiene menos de 150 filas: `inconclusive`.
- (a) = D / (D + N). Umbral: al menos el 60%.
- Dato informativo, no decide: D / total de filas sin S.

## 4. Señal (b)
- Base = filas D con tenia_original "sí" o "no" (sin "sin dato").
- (b) = "sí" / base. Umbral: más del 50%.

## 5. Resultado (regla del diseño, sin cambios)
| (a) | (b) | Resultado | Decisión |
|---|---|---|---|
| ≥ 60% | > 50% | `passed` | continue → usability-test con 5 shoppers |
| ≥ 60% | ≤ 50% | `failed` | change → versión que avisa al grabar o al sacar la foto, con su propio test |
| < 60% | cualquiera | `failed` | discard → se reabre A4 (`ciclo-devolucion`) |

Registrar también: n total, n por categoría, n excluidas (S y sin dato),
cantidad de agencias y el porcentaje de acuerdo.

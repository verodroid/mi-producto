---
source: survey
opportunity: verificacion-manual-qa
beliefs: "#4 [opportunity: verificacion-manual-qa] [value]"
survey_design: docs/product/evidence/surveys/2026-12-20-1555-verificacion-manual-qa.md
results: docs/product/evidence/surveys/respuestas_encuesta.csv
n: 34 completas (26 analistas de QA, 8 gerentes de cuenta)
---
# Análisis de encuesta: en qué se va el tiempo de QA en semana pico (agencias automotrices)

created: 2026-12-20 17:34

> Las fechas de `fecha_hora` del export están mal cargadas (según la autora, error de carga manual). Las respuestas son reales. Los contactos de R3 quedan solo en el CSV: acá se nombra a cada persona por su `respondent_id`.

## Denominador y límites

- **Filas:** 40. Completas: 34. Descalificadas: 4 (otra agencia, coordinación de campo, dirección, S3 = No). Parciales: 2 (R24, R36), que se excluyeron.
- **Analistas de QA:** 26 (objetivo: 20 ✓). Por plataforma: 17. Por mail: 9. Las 6 agencias tienen 4 o más.
- **Gerentes de cuenta:** 8 (objetivo: 6 ✓). Por plataforma: 4. Por mail: 4.
- **Alcance:** no se conoce el alcance de ninguno de los dos canales. Si la base son las 74 licencias del segmento, respondió como mínimo el 46%.
- **n < 30 en los dos segmentos:** todos los resultados son **orientativos**, es decir, patrones y no porcentajes con confianza. Según la regla de la encuesta, lo más fuerte que se puede proponer es `weakened`.
- **Sesgo:** los dos canales son de Incógnita. Solo responden usuarios activos, y el canal plataforma sobrerrepresenta a quienes revisan dentro de la herramienta (ver corte por canal).
- **Calidad:** no se pudieron deduplicar las respuestas entre canales, porque la clave agencia + rol + antigüedad es demasiado gruesa. Tres analistas respondieron en unos 2,5 minutos, contra 6 esperados (R07, R17, R21). Se mantienen, marcados.

## Objetivo 1: cuánto pesa cada tarea en semana pico (solo QA, n=26)

**Lo que se creía (creencia #4):** el cruce de narrativa, puntajes y condiciones es lo que más tiempo lleva.

**Q1: horas en semana pico.** 10 a 20: 4. 21 a 30: 9. 31 a 40: 9. Más de 40: 4.

**Q2: ranking.**

| Tarea | 1.º lugar | Top 2 | Rango medio |
|---|---|---|---|
| Pedir datos faltantes y esperar la corrección | **14 (54%)** | 22 | **1,62** |
| Cruzar narrativa con puntajes | 8 (31%) | 17 | 2,08 |
| Controlar contra condiciones y promociones | 2 (8%) | 6 | 3,27 |
| Armar el resumen o el informe | 1 | 4 | 3,96 |
| Detectar visitas dudosas | 1 | 3 | 4,08 |

En la casilla de escape aparecieron "Reasignar visitas que se cayeron y coordinar con campo" (QA) y "Reuniones con la marca" (gerente de cuenta).

**Q3: qué hizo lento el reporte que más tardó.**

| Motivo | Respuestas |
|---|---|
| Faltaban fotos, audios o datos | 11 |
| Narrativa y puntajes que no coincidían | 6 |
| Condición o promoción | 3 |
| Consultar a otra persona | 2 |
| Sospecha de fraude | 2 |
| Otro | 2 (concesionaria renombrada; reporte cargado en la visita equivocada) |

**Regla de decisión (escrita antes de ver los datos):**
- Ponen el cruce o las condiciones primeros en Q2: 10 de 26 (38%), menos de la mitad.
- En Q3 el patrón es el mismo: 9 de 26 (35%).
- **Q2 y Q3 coinciden, así que se propone `weakened` para la parte de tiempo de la creencia #4.**

**Corte por antigüedad (Q10): el hallazgo más fuerte.**

| | Menos de 1 año (n=5) | 1 a 3 años (n=12) | Más de 3 años (n=9) |
|---|---|---|---|
| 1.º lugar en Q2 | **cruce o condiciones: 5 de 5** | datos faltantes 7, cruce 4 | **datos faltantes: 7 de 9** |
| Q3 | condición 3, narrativa 2 | faltantes 6 | faltantes 5 |
| Q9: aprueba sin terminar de revisar | **"Seguido" 3 de 5** | "A veces" 7 | "Rara vez" o "Nunca" 8 |
| Q7: "No sé, los reclamos no me llegan" | **4 de 5** | 2 | 1 |

La creencia #4 se cumple en los analistas novatos (el perfil de Joaquín Medina) y no se cumple en los expertos (el de Natalia Ferreyra). Con n=5, este corte es una señal fuerte, pero todavía hay que confirmarlo.

**Q6: dónde consultan las condiciones y promociones (n=26, opción múltiple).**

| Fuente | Menciones |
|---|---|
| Manual o PDF del cliente | 17 |
| Mails | 10 |
| De memoria | 8 |
| Chat del equipo | 8 |
| Planilla propia | 6 |
| No controla condiciones | 4 |
| **La plataforma** | **1** |

21 de 26 consultan 2 fuentes o más. El control de condiciones existe como tarea y está disperso, aunque no es la que más tiempo lleva.

**Decisión:** el centro del problema en semana pico no es el cruce sino la espera por datos faltantes, con la excepción de los novatos. Antes de pasar a solución, hay que reformular o segmentar la creencia #4.

## Objetivo 2: para qué se usa la planilla exportada

**Lo que se creía:** el 41% de los lotes exportados es evidencia de cruce manual. Si la planilla se usa sobre todo para armar el informe, la creencia se debilita.

**Q4 (QA):** nunca 3, 1 o 2 veces por mes 9, semanal 8, varias veces por semana 5, todos los días 1.

**Q5 (analistas que exportan, n=23):**

| Uso | Menciones |
|---|---|
| Seguimiento de pendientes, devueltos y corregidos | **14** |
| Cruzar narrativas con puntajes | **13** |
| Condiciones y promociones | 7 |
| Comparar con visitas anteriores | 3 |
| Pasársela a otra persona | 3 |
| Armar el informe | **3** |

Solo 7 de 23 (30%) la usan únicamente para el informe, el seguimiento o para pasársela a alguien. Entre los gerentes de cuenta, los 8 la usan para el informe.

**Lo que muestran los datos:** la exportación de los analistas sí es evidencia de cruce manual, así que esta parte de la creencia **no se debilita**. Pero aparece un uso que la creencia no preveía: **la planilla funciona como tablero de seguimiento del ida y vuelta con el shopper.**

**Q12: qué hacen fuera de la plataforma (codificado).**

| Tema | Menciones | Quiénes |
|---|---|---|
| Informe completo | 7 | sobre todo gerentes de cuenta |
| Seguimiento de devueltos y pendientes | 6 | |
| Planilla propia de promociones | 3 | |
| Cruce lado a lado | 2 | |
| Checklist de completitud o historial de shoppers | 2 | |
| Todo en la plataforma | 1 | |

> "Llevo en un excel cuáles devolví y a quién, la plataforma me dice el estado pero no cuántas veces fue y vino." (R01, QA, más de 3 años)
> "En la plataforma no veo dos reportes a la vez así que bajo todo y reviso en Excel, me es más rápido." (R16, QA, más de 3 años)

**Decisión:** la exportación confirma el cruce manual y además pide seguimiento del ciclo de devolución, una necesidad que hoy no está en el alcance de la oportunidad.

## Objetivo 3: qué errores reclama la marca

**Lo que se creía:** los errores que detecta la marca son mayormente de cruce o de condiciones.

**Q7 (todos, n=34):**

| Respuesta | n |
|---|---|
| Sí, una vez | 9 |
| Sí, 2 o 3 veces | 6 |
| Sí, más de 3 veces | 2 |
| No | 10 |
| **No sé, los reclamos no me llegan** | **7 (21%)** |

El "No sé" queda por debajo del umbral de un tercio, así que la parte de errores se puede medir con esta encuesta. Pero entre los novatos son 4 de 5.

**Q8 (último reclamo, n=17):**

| Tipo de error | n | De gerentes de cuenta |
|---|---|---|
| Puntaje que no coincidía | 5 | |
| Dato mal copiado en el informe | 4 | 3 |
| Foto o audio | 3 | |
| Condición o promoción | 3 | |
| Informe tarde | 1 | |
| Otro: "la marca cambió el criterio de un ítem después de aprobado" | 1 | |

- Errores de revisión (puntaje + condición): 8 de 17 (47%).
- Errores de otro tipo (dato mal copiado, foto o audio, tarde): 8 de 17 (47%).
- **No se supera la mitad, así que la parte de errores no se debilita: el resultado es mixto.**

Lo que divide los errores es el rol: los de QA son de revisión y los de los gerentes de cuenta nacen en el informe.

**Decisión:** la parte de errores de la creencia #4 sigue abierta. Para medirla mejor hacen falta datos propios de reclamos o la encuesta a managers de marca.

## Corte por canal (QA)

| | Plataforma (n=17) | Mail (n=9) |
|---|---|---|
| 1.º lugar en Q2: cruce | 7 (41%) | 1 (11%) |
| 1.º lugar en Q2: datos faltantes | 8 (47%) | 6 (67%) |
| Exportan varias veces por semana | 0 | 5 |
| Q7 "No sé" | 3 | 4 |

La diferencia va en la dirección que la Distribución anticipaba, así que **es primero un hallazgo sobre la muestra**: el canal propio sobrerrepresenta a quienes revisan dentro de la plataforma y, con ellos, el peso del cruce. Si el canal mail se acerca más a la población, la creencia #4 queda todavía más débil. Con n=9 en mail, es solo una señal.

## Preguntas abiertas: Q11, lo más difícil en semana pico (22 respuestas con contenido)

| Tema | Menciones | Cita |
|---|---|---|
| Espera e ida y vuelta con el shopper por faltantes | 6 | "El shopper tarda 2 o 3 días en mandar la foto que falta y la ola no cierra… cuando llega lo tengo que volver a leer entero." (R01) / "Devolvés el reporte y el shopper contesta cuando quiere, a veces después del cierre, y ahí ya lo aprobás como está." (R09) |
| Promociones cambiantes o dispersas | 4 | "Cada mes cambian y el PDF viejo sigue dando vueltas en el drive, ya me pasó de evaluar con la versión anterior." (R31) / "La marca cambia promociones a mitad de ola y nadie avisa a QA." (R18, gerente de cuenta) |
| Volumen que lleva a aprobar sin revisar | 4 | "Cuando se viene el cierre y faltan 30 reportes los apruebo igual y que sea lo que dios quiera." (R27) |
| Informe: copiar y pegar, plazos, cuadrar números | 3 | "Copio y pego números de una planilla a slides y ahí se me escapan errores. El último reclamo fue justo eso." (R03, gerente de cuenta) |
| Cruce con narrativa ambigua o larga | 3 | "El vendedor 'ofreció' el test drive pero no sé si cuenta si lo ofreció al final. Lo consulto y pierdo media mañana." (R13) |
| No hay vuelta del error | 2 | "No me entero si la marca se quejó de algo que aprobé. Si me equivoco nunca lo sé." (R19) |
| Fraude e historial del shopper | 1 | "Para confirmarlo tengo que buscar a mano sus reportes anteriores uno por uno. Me llevó una tarde entera." (R25) |

## Insights (por impacto)

1. **El cuello de botella principal en semana pico es la espera por datos faltantes, no el cruce.**
   - Evidencia: 54% lo pone primero en Q2, 11 de 26 en Q3 y 6 menciones abiertas. El cruce viene segundo y sigue pesando: 17 de 26 lo ponen en el top 2.
   - Implicancia: el alcance de la oportunidad debería incluir la completitud del reporte al cargarlo y el ciclo de devolución, o explicar por qué los deja afuera.
   - **Por qué (para entrevistas):** ¿la espera es tiempo de trabajo o tiempo bloqueado? ¿Qué falta más seguido, y por qué el shopper no lo manda?
2. **El cruce y las condiciones son el problema del analista novato.**
   - Evidencia: los 5 novatos los ponen primeros, 3 de 5 aprueban sin terminar "seguido" y 4 de 5 no se enteran de los reclamos.
   - Implicancia: el segmento de la creencia #4 podría ser "analistas con menos de 1 año" y no "agencias". Eso cambia el valor (onboarding y criterio, no velocidad) y quizás también el comprador.
   - **Por qué:** ¿a quién consultan, cuánto los frena y cuánta rotación tienen las agencias?
3. **El circuito de aprendizaje está cortado.**
   - Evidencia: 7 respuestas "No sé" en Q7, R19, y la marca cambia promociones o criterios sin avisar a QA (R18, R31, el "Otro" de Q8).
   - Implicancia: el error reclamado no vuelve a quien lo cometió.
   - **Por qué:** ¿por dónde entra hoy el reclamo y dónde se corta?
4. **La planilla exportada también es un sistema de seguimiento.**
   - Evidencia: 14 de 23 la usan para eso, más 6 menciones en Q12.
   - Implicancia: la plataforma muestra el estado del reporte pero no la historia del ida y vuelta.
5. **Los errores reclamados se reparten entre la revisión y el informe, y el rol decide cuál aparece.**
   - Evidencia: 3 de los 6 reclamos de los gerentes de cuenta fueron "dato mal copiado".
   - Implicancia: armar el informe es un punto de falla aparte, fuera de la creencia #4.

## Grupo para reclutar entrevistados

Incluye a quienes respondieron R1 = Sí y R2 = Sí y dejaron contacto. Los contactos están en el CSV. Los que contradicen la creencia #4 van primero.

**Contradicen la #4:**

| ID | Rol | Motivo |
|---|---|---|
| R28 | QA, más de 3 años | Informe primero en Q2; usa la planilla para informe y seguimiento; último reclamo: dato mal copiado. Es analista y gerente de cuenta a la vez. |
| R01 | QA, más de 3 años | Datos faltantes primero en Q2; último reclamo: foto o audio. |
| R15 | QA, 1 a 3 años | Datos faltantes primero en Q2; último reclamo: foto o audio. |
| R25 | QA, 1 a 3 años | Detectar visitas dudosas primero en Q2; último reclamo: foto o audio. |
| R09 | QA, más de 3 años | Datos faltantes primero en Q2; usa la planilla solo para seguimiento y para pasarla. |
| R10 | QA, 1 a 3 años | Datos faltantes primero en Q2. |
| R19 | QA, más de 3 años | Datos faltantes primero en Q2; los reclamos no le llegan. |
| R40 | QA, 1 a 3 años | Datos faltantes primero en Q2, aunque su último reclamo fue de puntaje (caso mixto). |
| R03 | Gerente de cuenta | Último reclamo: dato mal copiado. |
| R32 | Gerente de cuenta | Último reclamo: dato mal copiado. |

R08 (gerente de cuenta, último reclamo: informe tarde) y R27 (QA, datos faltantes) aceptaron la conversación pero no dejaron contacto.

**Confirman la #4:**

| ID | Rol | Motivo |
|---|---|---|
| R04 | QA, novato | Condiciones primero en Q2. |
| R13 | QA, novato | Cruce primero en Q2. |
| R23 | QA, novato | Condiciones primero en Q2; último reclamo: condición. |
| R39 | QA, novato | Cruce primero en Q2. |
| R16 | QA, más de 3 años | Cruce primero en Q2; revisa en Excel. |
| R20 | QA, 1 a 3 años | Cruce primero en Q2. |
| R31 | QA, 1 a 3 años | Cruce primero en Q2. |
| R18 | Gerente de cuenta | Último reclamo: condición. |

## Contraste con las creencias

- **#4 [opportunity: verificacion-manual-qa] [value]:**
  - Parte de tiempo: cumple la regla de decisión, así que se propone `weakened`.
  - Parte de exportación: no se debilita.
  - Parte de errores: mixta.
  - El n es menor a 30, así que no corresponde `contradicted`.

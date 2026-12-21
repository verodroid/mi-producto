---
created: 2026-12-21 11:32
opportunity: reportes-incompletos-qa
solutions: docs/product/opportunities/reportes-incompletos-qa/solutions.md
status: ready
---

# Tests de solución para: Reportes incompletos que vuelven a QA una y otra vez

## Por qué testear

Se prueban dos alternativas: A3 (`guia-chequeo-campo`) y A1 (`validacion-en-carga`). Las dos tienen el problema bien respaldado y ninguna tiene evidencia sobre la solución. Sabemos que el chequeo manual funciona en las agencias que lo armaron solas, pero no si una agencia lo adopta cuando se lo entregamos. Tampoco sabemos qué parte de todas las devoluciones se puede detectar al enviar: los dos casos contados salen de 2 agencias.

## T1. guia-chequeo-campo: guía mostrada con pedido de compromiso

- **Test status:** ready
- **Designed:** 2026-12-21
- **Belief under test:** #12 [feature: guia-chequeo-campo] [value] "Al menos la mitad de las agencias automotrices sin chequeo de campo que reciben la guía la adoptan en su próxima ola, y su tasa de devolución por datos faltantes baja al menos un 30%." Este primer paso prueba solo la mitad de la adopción. La baja de devoluciones se prueba en el paso siguiente.
- **Risk:** [value]
- **Test type:** prototype-shown
- **What we do:**
  1. Customer Success agenda una conversación de 30 minutos con el dueño o gerente de operaciones y el coordinador de campo de cada agencia.
  2. Se muestra la guía de chequeo de campo (una página) y la guía para shoppers (una página).
  3. Se cuenta el resultado en las agencias que ya lo hacen, sin nombrarlas: "unas dos horas de campo por ola, y dejaron de perseguir audios".
  4. Se pide un compromiso concreto para su próxima ola: el nombre de la persona de campo que hará el chequeo, la fecha de cierre de la ola, y el acuerdo de mandar su conteo de devoluciones por datos faltantes de la última ola y de la próxima.
  5. Si no se comprometen, se pregunta por qué y se registra el motivo textual.
  6. El compromiso se confirma por escrito (mail o WhatsApp) dentro de los 5 días hábiles siguientes. Si no llega la confirmación, no cuenta.
- **With whom:** de 4 a 6 agencias automotrices, sin chequeo de campo antes de QA (se confirma con una pregunta al agendar). Se reclutan por Customer Success, empezando por las que la plataforma muestra con más devoluciones. Mirada Sur y Vértice son candidatas por las entrevistas. Mínimo 4: con menos, el resultado es `inconclusive`.
- **Material needed:**
  - Guía de chequeo de campo de una página, armada a partir del proceso que describieron las entrevistas: audio presente y con la duración esperada, fotos con fecha y en la cantidad que pide la marca, y datos de la visita completos.
  - Guía para shoppers de una página: por qué se devuelve cada cosa, y que no pasen las fotos por WhatsApp porque se borran los metadatos.
  - Guion de la conversación, con el pedido de compromiso textual.
  - Planilla de registro por agencia: se comprometió sí o no, persona y fecha, confirmación escrita sí o no, motivo si no se comprometió, y quién estaba en la conversación.
  - Queda afuera a propósito: cualquier pantalla o mockup de software, precios, y cualquier mención de A1 o de otra alternativa. Tampoco se nombra a ninguna agencia entrevistada.
- **Material:** [materials/t1-guia-chequeo-campo/](materials/t1-guia-chequeo-campo/): guía de chequeo de campo, guía para shoppers, guion de la conversación, mensajes (agendar y confirmación) y planilla de registro
- **Duration:** 1 semana de conversaciones, más 5 días hábiles para las confirmaciones.
- **Signal and threshold:** cantidad de agencias con compromiso confirmado por escrito (persona, fecha y acuerdo de compartir el conteo). **Pasa si se compromete al menos la mitad** de las agencias que conversaron. "Nos parece útil" no cuenta.
- **Decision rule:**
  - continue si se compromete al menos la mitad.
  - change si se compromete menos de la mitad pero la mayoría de las que no se comprometen aceptan solo la guía para shoppers. Esa versión reducida necesita su propio test.
  - discard si se compromete menos de la mitad. En ese caso, el motivo decide qué sigue: si la mayoría dice que le falta una herramienta para hacerlo (seguimiento, cola, registro), se reabre A2. Si la mayoría dice que a campo le falta tiempo, A2 tampoco lo resolvería y queda en espera.
- **Expected provenance:** real
- **Next step if it passes:** `concierge` en las agencias que se comprometieron, durante su próxima ola. Se mide la tasa de devolución por datos faltantes contra la ola anterior, con el umbral de la #12: bajar al menos un 30%.

## T2. validacion-en-carga: cuántas devoluciones se podían detectar al enviar

- **Test status:** ready
- **Designed:** 2026-12-21
- **Belief under test:** #13 [feature: validacion-en-carga] [value] "Al menos el 60% de las devoluciones por datos faltantes son de algo que se puede detectar al enviar el reporte (audio más corto de lo esperado, fotos sin metadatos o con otra fecha), y en esos casos el shopper todavía tiene el archivo original."
- **Risk:** [value]
- **Test type:** technical-test
- **What we do:**
  1. **Condición previa:** tech confirma si la plataforma guarda el motivo o el comentario de cada devolución, y el reenvío posterior. Si no los guarda, se usan los Excel de devueltos de 2 o 3 agencias. Luciana y Daniela tienen uno con la columna "qué falta". Con eso baja el n, y se registra en el resultado.
  2. Se extraen las devoluciones de las últimas 3 olas de cuentas automotrices: una muestra aleatoria de hasta 300, de al menos 4 agencias. Mínimo 150 devoluciones; con menos, el resultado es `inconclusive`.
  3. Dos personas clasifican cada devolución por separado, con la clave de clasificación:
     - **Detectable al enviar:** audio ausente o más corto que el mínimo del tipo de visita, foto sin metadatos, fecha de la foto distinta de la fecha de la visita, o faltan fotos obligatorias por cantidad.
     - **No detectable:** foto incorrecta o de otro lugar, problema en la narrativa o el puntaje, u otro.
  4. Si las dos personas coinciden en menos del 80% de los casos, se ajusta la clave y se reclasifica una vez. Si siguen sin coincidir, el resultado es `inconclusive`.
  5. Para cada devolución detectable, se mira cómo terminó: reenviada y aprobada sin volver por el mismo motivo (el shopper tenía el original), o anulada o reenviada otra vez con el mismo problema (no lo tenía).
- **With whom:** sin participantes. Son datos de la plataforma o de los Excel de devueltos de las agencias. La extracción es de tech; la clasificación, de la PM más una analista de QA.
- **Material needed:**
  - Clave de clasificación con los criterios de arriba y 2 ejemplos por categoría.
  - Planilla de clasificación: id de la devolución, agencia, motivo textual, categoría según cada clasificadora, cómo terminó, y si el shopper tenía el original.
  - Pedido de extracción para tech: qué campos y qué olas.
  - Queda afuera a propósito: no se le pregunta nada a los shoppers ni a las agencias, y no se diseña ninguna pantalla de validación.
- **Material:** [materials/t2-validacion-en-carga/](materials/t2-validacion-en-carga/): pedido de extracción para tech, clave de clasificación, planilla de clasificación (CSV) y lectura del resultado. Condición previa cumplida: la plataforma guarda el motivo de la devolución (2026-12-21). La señal (a) se calcula sobre las devoluciones por datos faltantes, como dice la creencia #13 (lectura acordada el 2026-12-21).
- **Duration:** 2 semanas: la confirmación de tech y la extracción, y después la clasificación.
- **Signal and threshold:**
  - (a) Porcentaje de devoluciones detectables al enviar. **Umbral: al menos el 60%.**
  - (b) Entre las detectables, porcentaje en que el shopper tenía el original. **Umbral: más del 50%.**
  - **Pasa si se cumplen las dos.**
- **Decision rule:**
  - continue si se cumplen (a) y (b).
  - change si se cumple (a) pero no (b): lo que falta se puede detectar, pero el archivo ya se perdió. En ese caso, la versión a probar avisa en el momento de grabar o de sacar la foto dentro de la app, y no al enviar. Esa versión necesita su propio test.
  - discard si no se cumple (a). En ese caso se reabre A4 (`ciclo-devolucion`), como indica el archivo de soluciones.
- **Expected provenance:** real
- **Next step if it passes:**
  - Un `usability-test` con un prototipo de la carga con validaciones y 5 shoppers del segmento, que incluya una carga sin señal. Prueba el riesgo de que el shopper abandone la visita o la cargue mal.
  - Después, un `technical-test` de tech sobre los metadatos de fotos subidas desde la galería.

## Resultados

### Ensayo sintético de T1 y del concierge (2026-12-21)

- **Provenance:** synthetic. Es un ensayo de punta a punta con datos inventados
  ([materials/t1-guia-chequeo-campo/ensayo-sintetico/](materials/t1-guia-chequeo-campo/ensayo-sintetico/)
  y `docs/product/evidence/field-checks/`). No es evidencia: no decide T1, no decide A3
  y no anota la #12.
- **T1 (compromiso):** 8 agencias contactadas, 1 excluida por tener chequeo, 7 que conversaron.
  5 compromisos confirmados por escrito en plazo (71%): en el ensayo daría `passed`.
- **Concierge:** sobre el total, la devolución baja de 22,0% a 11,1% (49%). Por agencia,
  baja al menos un 30% en 3 de 5. Las dos que no llegan chequearon en tanda o dos veces
  por semana, no el mismo día.
- **T2:** `not run`. `registro-faltantes.csv` no es la fuente diseñada (son faltantes
  encontrados por campo, no devoluciones de QA), y además es sintético.
- **Qué hay que corregir antes de la corrida real:**
  1. Fijar si el 30% del concierge se mide sobre el total o por agencia.
  2. Que el compromiso de T1 incluya chequear el mismo día, o registrar la frecuencia aparte.
  3. Agregar a la planilla: confirmación tardía con ejecución, quién se comprometió por
     quién, tiempo de campo y mínimos de audio definidos o no.
  4. Agregar a la guía una salida para los faltantes que nunca se van a poder conseguir,
     los tipos de visita de competencia y de demostración, y cómo ver la fecha de una foto.
  5. Diseñar el concierge como T3, con su propio umbral.
- **Decisión:** ninguna. La corrida real de T1 sigue pendiente.

## Decisión

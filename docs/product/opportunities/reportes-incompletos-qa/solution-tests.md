---
created: 2026-12-21 11:32
opportunity: reportes-incompletos-qa
solutions: docs/product/opportunities/reportes-incompletos-qa/solutions.md
status: designed
---

# Tests de solución para: Reportes incompletos que vuelven a QA una y otra vez

## Por qué testear

Se prueban dos alternativas: A3 (`guia-chequeo-campo`) y A1 (`validacion-en-carga`). Las dos tienen el problema bien respaldado y ninguna tiene evidencia sobre la solución. Sabemos que el chequeo manual funciona en las agencias que lo armaron solas, pero no si una agencia lo adopta cuando se lo entregamos. Tampoco sabemos qué parte de todas las devoluciones se puede detectar al enviar: los dos casos contados salen de 2 agencias.

## T1. guia-chequeo-campo: guía mostrada con pedido de compromiso

- **Test status:** designed
- **Designed:** 2026-12-21 (revisado el 2026-12-21 después del ensayo sintético)
- **Belief under test:** #12 [feature: guia-chequeo-campo] [value] "Al menos la mitad de las agencias automotrices sin chequeo de campo que reciben la guía la adoptan en su próxima ola, y su tasa de devolución por datos faltantes baja al menos un 30%." Este paso prueba la adopción. La baja de devoluciones se prueba en T3.
- **Risk:** [value]
- **Test type:** prototype-shown
- **What we do:**
  1. Customer Success agenda una conversación de 30 minutos con el dueño o gerente de operaciones y con **la persona de campo que haría el chequeo**.
  2. Se muestra la guía de chequeo de campo y la guía para shoppers.
  3. Se cuenta el resultado en las agencias que ya lo hacen, sin nombrarlas.
  4. Se pide un compromiso concreto para la próxima ola:
     - la persona de campo que hará el chequeo;
     - **que cada reporte se chequee dentro de las 24 horas de cargado;**
     - la fecha de cierre de la ola;
     - el acuerdo de compartir el conteo de devoluciones.
  5. Si no se comprometen, o se comprometen a otra frecuencia, se pregunta por qué y se registra el motivo textual.
  6. El compromiso se confirma por escrito dentro de los 5 días hábiles siguientes.
- **With whom:** de 4 a 6 agencias automotrices sin chequeo de campo antes de QA (se confirma al agendar), reclutadas por Customer Success. Mínimo 4; con menos, el resultado es `inconclusive`.
- **Material needed:**
  - **Guía de chequeo de campo**, con lo que ya tenía más:
    - chequear dentro de las 24 horas de la carga, con el motivo: después el shopper ya borró los archivos;
    - una tabla de tipos de visita que la agencia completa con los que usa (incluidos competencia y demostración en campo), con su mínimo de audio. Si la agencia no tiene un mínimo para un tipo, en ese tipo solo se controla que haya audio y que no se corte;
    - una salida para lo que no se puede conseguir: después de 2 pedidos o 24 horas, el reporte pasa a QA marcado "faltante no recuperable" y decide la cuenta;
    - cómo ver la fecha y la hora de una foto en la plataforma, con una captura que aporta producto.
  - **Guía para shoppers**, con lo que ya tenía más: el teléfono en modo avión durante el test drive, y mandar las fotos como documento, no como foto.
  - **Guion de la conversación**, con el pedido de 24 horas dicho textual.
  - **Mensajes** para agendar y para confirmar, con las 24 horas en la confirmación.
  - **Planilla de registro por agencia**, con lo que ya tenía más: frecuencia de chequeo ofrecida; si la persona que hará el chequeo estuvo en la conversación; fecha de la confirmación aunque llegue fuera de plazo; si la agencia tiene mínimos de audio definidos; cuánto tiempo de campo dice poder dar.
  - Queda afuera a propósito: pantallas o mockups de software, precios, menciones de A1 o de otras alternativas, y nombres de agencias entrevistadas.
- **Material:** [materials/t1-guia-chequeo-campo/](materials/t1-guia-chequeo-campo/) (versión anterior al ensayo; hay que rearmarla con /build-solution-test)
- **Duration:** 1 semana de conversaciones, más 5 días hábiles para las confirmaciones.
- **Signal and threshold:** cantidad de agencias con compromiso confirmado por escrito, dentro de plazo, con persona, **chequeo dentro de las 24 horas**, fecha y acuerdo de compartir el conteo. **Pasa si se compromete al menos la mitad** de las agencias que conversaron.
  - No cuentan: un compromiso con otra frecuencia (queda "parcial") ni una confirmación fuera de plazo, aunque la agencia haga el chequeo.
- **Decision rule:**
  - continue si se compromete al menos la mitad → T3.
  - change si se compromete menos de la mitad pero la mayoría de las que no se comprometen aceptan solo la guía para shoppers. Esa versión reducida necesita su propio test.
  - discard si se compromete menos de la mitad. El motivo decide qué sigue:
    - falta una herramienta → se reabre A2;
    - falta tiempo de campo, incluidos los compromisos "parciales" por frecuencia → A2 tampoco lo resolvería, y se refuerza A1, que no usa tiempo de campo.
- **Expected provenance:** real
- **Next step if it passes:** T3.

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

## T3. guia-chequeo-campo: concierge de una ola

- **Test status:** designed
- **Designed:** 2026-12-21
- **Belief under test:** #12 [feature: guia-chequeo-campo] [value], en su segunda mitad: "…y su tasa de devolución por datos faltantes baja al menos un 30%."
- **Risk:** [value]
- **Test type:** concierge
- **What we do:**
  1. **Solo corre si T1 pasa**, en las agencias cuyo compromiso contó para el umbral de T1.
  2. Antes de la ola, Customer Success hace una puesta en marcha de 30 minutos con la persona de campo: completan juntos la tabla de tipos de visita y mínimos, y se revisa cómo ver la fecha de las fotos.
  3. Durante la ola, campo aplica la guía y completa su registro diario. Customer Success hace un seguimiento semanal de 15 minutos, sin hacer el chequeo por la agencia.
  4. Las devoluciones por datos faltantes, de la ola anterior y de la ola con la guía, se cuentan **con los datos de la plataforma**, con el mismo motivo de devolución para las dos olas. El conteo que manda la agencia se usa solo si la plataforma no lo tiene.
  5. Al cierre se pregunta: "¿Lo van a seguir haciendo en la próxima ola?". Se registra sí o no y el motivo.
- **With whom:** las agencias que contaron para T1. Mínimo 4; con menos, el resultado es `inconclusive`.
- **Material needed:**
  - Guion de la puesta en marcha y del seguimiento semanal.
  - Registro diario de campo: reportes chequeados, fecha y hora de carga y de chequeo, qué faltaba, pedidos, resolución, faltantes no recuperables y tiempo de campo.
  - Planilla por agencia:
    - devoluciones por datos faltantes sobre el total, ola anterior y ola con la guía;
    - porcentaje de reportes chequeados dentro de las 24 horas;
    - tiempo de campo total;
    - visitas anuladas o rehechas en las dos olas;
    - días hábiles de atraso del cierre contra la ola anterior;
    - "lo van a seguir haciendo" (sí o no, y motivo);
    - provenance.
  - Pedido a tech: conteo de devoluciones por motivo, por agencia, para las dos olas.
  - Queda afuera a propósito: que Customer Success haga el chequeo, pantallas de software, y cualquier mención de A1.
- **Material:**
- **Duration:** una ola (de 2 a 4 semanas), más 1 semana para los conteos de la plataforma.
- **Signal and threshold:** baja relativa de la tasa de devolución por datos faltantes, de la ola anterior a la ola con la guía. **Pasa si se cumplen las dos condiciones:**
  - la baja sobre el total de las agencias es de al menos un 30%;
  - al menos la mitad de las agencias baja un 30% o más.
- **Decision rule:**
  - continue si pasa y, en la mayoría de las agencias, la ola no cierra más de 2 días hábiles tarde ni hay más visitas anuladas o rehechas que en la ola anterior.
  - change si pasa pero falla esa guarda (la guía baja devoluciones a costa de atrasar el cierre o rehacer visitas), o si la baja total es de al menos un 30% pero menos de la mitad de las agencias llega. En los dos casos se ajusta la guía según dónde falló (la salida para faltantes no recuperables, o la condición que distingue a las agencias que llegan), y la nueva versión necesita su propio test.
  - discard si la baja total es menor al 30%. El registro diario dice si lo que quedó sin resolver se podía detectar al enviar, y ese dato pasa a T2 y A1.
- **Expected provenance:** real
- **Next step if it passes:** A3 no lleva spec, porque no es software. Customer Success la distribuye al resto del segmento y en la ola siguiente se mide si las agencias la siguen aplicando sin acompañamiento. Las faltas que siguen llegando a QA se usan para A1.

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

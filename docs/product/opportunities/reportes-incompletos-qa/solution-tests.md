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
     - **Detectable al enviar:** audio ausente o más corto que el mínimo que esa agencia configuró para el tipo de visita, foto sin metadatos, fecha de la foto distinta de la fecha de la visita, o faltan fotos obligatorias por cantidad.
     - **No detectable:** foto incorrecta o de otro lugar, problema en la narrativa o el puntaje, u otro.
  4. Si las dos personas coinciden en menos del 80% de los casos, en el total o en los motivos ambiguos que la PM marca antes de clasificar, se ajusta la clave y se reclasifica una vez. Si siguen sin coincidir, el resultado es `inconclusive`.
  5. Para cada devolución detectable, se mira cómo terminó: reenviada y aprobada, o devuelta de nuevo por otro motivo (el shopper tenía el original); o anulada o reenviada otra vez con el mismo problema (no lo tenía). La unidad es la devolución.
- **With whom:** sin participantes. Son datos de la plataforma o de los Excel de devueltos de las agencias. La extracción es de tech; la clasificación, de la PM más una analista de QA.
- **Material needed:**
  - Clave de clasificación con los criterios de arriba y 2 ejemplos por categoría.
  - Planilla de clasificación: id de la devolución, agencia, motivo textual, categoría según cada clasificadora, cómo terminó, y si el shopper tenía el original.
  - Pedido de extracción para tech: qué campos y qué olas.
  - Queda afuera a propósito: no se le pregunta nada a los shoppers ni a las agencias, y no se diseña ninguna pantalla de validación.
- **Material:** [materials/t2-validacion-en-carga/](materials/t2-validacion-en-carga/): pedido de extracción para tech, clave de clasificación, planilla de clasificación (CSV) y lectura del resultado. Condición previa cumplida: la plataforma guarda el motivo de la devolución (2026-12-21). La señal (a) se calcula sobre las devoluciones por datos faltantes, como dice la creencia #13 (lectura acordada el 2026-12-21). Clave, planilla, pedido de extracción y lectura revisados el 2026-12-21 después del ensayo sintético: ambiguos marcados y con acuerdo propio, mínimo de audio por agencia, "devuelto de nuevo por otro motivo" cuenta como que tenía el original, unidad por devolución y (b) por tipo de faltante como dato informativo.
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

## T4. validacion-en-carga: usabilidad de la carga con controles

- **Test status:** designed
- **Designed:** 2026-12-21
- **Belief under test:** #14 [feature: validacion-en-carga] [usability] "Los shoppers con poca experiencia digital y celulares de gama media, como Rubén, completan la carga con los controles sin abandonarla y sin dejar de aceptar visitas de la agencia."
- **Risk:** [usability]
- **Test type:** usability-test
- **What we do:**
  1. **Solo corre si T2 pasa.** Es el siguiente paso de T2.
  2. Sesiones individuales de 40 minutos, presenciales, con el celular del shopper y un prototipo navegable de la carga con los controles de los niveles 1 y 2 del [plan de exposición](../../features/validacion-en-carga/exposure-plan.md).
  3. Cada shopper hace 6 tareas, sin ayuda de quien conduce:
     - T4.1: abrir una visita de test drive y decir qué tiene que traer;
     - T4.2: enviar un reporte cuyo audio se cortó a los 2 minutos en la app, con la grabación completa en la grabadora del celular;
     - T4.3: enviar un reporte con una foto que se pasó por WhatsApp, con el original en la galería;
     - T4.4: cargar sin señal (modo avión) y decir si el reporte se envió y cuándo puede borrar las fotos;
     - T4.5: enviar un reporte cuyo audio de verdad no existe;
     - T4.6: enviar una visita de salón que duró 10 minutos.
  4. Se registra por tarea: si la completó, en cuánto tiempo, si pidió ayuda, y qué dijo en voz alta.
  5. Al final se pregunta: "Si la app de esta agencia funcionara así, ¿seguirías aceptando sus visitas?". Se registra sí o no y el motivo.
- **With whom:** 5 shoppers que hacen visitas automotrices, reclutados por las coordinadoras de campo de 2 o 3 agencias del segmento. Al menos 3 de más de 55 años o con poca experiencia digital, al menos 3 con Android de gama media y al menos 2 que trabajen para más de una agencia.
- **Material needed:** prototipo navegable de la carga, guion de la sesión con las 6 tareas, archivos de prueba en el celular (audio completo en la grabadora, foto original en la galería y su copia de WhatsApp), planilla de observación por tarea.
  - Queda afuera a propósito: el conteo por shopper y la marca de fecha distinta, que son de QA.
- **Material:** prototipo y guion pendientes. Ensayo sintético en [materials/t4-usabilidad-carga/ensayo-sintetico/](materials/t4-usabilidad-carga/ensayo-sintetico/).
- **Duration:** 1 semana de sesiones, más 2 días de análisis.
- **Signal and threshold:**
  - **Falla una sesión** si el shopper no logra enviar en alguna tarea, o si en T4.2 o T4.3 envía con "no tengo el original" teniendo el archivo en el celular.
  - **Pasa si fallan como máximo 1 de las 5 sesiones**, según la refutación de la #14 (2 o más de 5).
- **Decision rule:**
  - continue si pasa → nivel 1 del plan de exposición (con la #16 y la #15 resueltas).
  - change si fallan 2 o más, pero las fallas se concentran en una misma tarea: se rediseña esa pantalla y se repite el test con 5 shoppers nuevos.
  - discard si fallan 2 o más en tareas distintas: frenar al enviar no es usable para este segmento, y se vuelve a la alternativa de avisar al grabar o al sacar la foto.
- **Expected provenance:** real
- **Next step if it passes:** el test técnico de metadatos de fotos de galería (#15) y el nivel 1.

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

### Ensayo sintético de T2 (2026-12-21)

- **Provenance:** synthetic. Es un ensayo de punta a punta con una extracción y dos
  clasificadoras simuladas
  ([materials/t2-validacion-en-carga/ensayo-sintetico/](materials/t2-validacion-en-carga/ensayo-sintetico/)).
  No es evidencia: no decide T2 y no anota la #13.
- **Cuentas:** 412 devoluciones de 5 agencias; muestra de 300; acuerdo del 82,7%.
  (a) = 67,1% (163 de 243) y (b) = 52,3% (78 de 149). En el ensayo daría `passed`.
- **Es frágil:** en los motivos ambiguos el acuerdo baja al 43%, y según qué
  clasificadora los resuelva, (a) va de 61,0% a 69,6%. Si las 6 devoluciones
  "reenviado y devuelto de nuevo por otro motivo" cuentan como "no lo tenía", (b) da
  48,3% y el resultado pasa a `failed`.
- **Qué hay que corregir antes de la corrida real:**
  1. Resolver en la clave "Audio cortado" sin duración y "Falta la foto de X", y medir
     el acuerdo también sobre los ambiguos.
  2. Fijar en la clave qué es "devuelto de nuevo por otro motivo" para (b).
  3. Usar el mínimo de audio de cada agencia, como dice la spec; sin mínimo, solo
     cuenta como D el audio ausente o que no se puede reproducir.
  4. Fijar la unidad (devolución o reporte) para los reportes devueltos más de una vez.
  5. Agregar a la planilla la opción del motivo, la duración del audio, la fecha de las
     fotos y el mínimo configurado.
  6. Registrar (b) por tipo de faltante, como dato informativo.
- **Correcciones aplicadas** el 2026-12-21 en los materiales de T2 (clave, planilla,
  pedido de extracción y lectura).
- **Decisión:** ninguna. La corrida real de T2 sigue pendiente de la extracción de tech.

### Segundo ensayo sintético de T1, sobre el diseño revisado (2026-12-21)

- **Provenance:** synthetic
  ([materials/t1-guia-chequeo-campo/ensayo-sintetico-2/](materials/t1-guia-chequeo-campo/ensayo-sintetico-2/)).
  Son 9 agencias distintas de las del primer ensayo, elegidas para tocar los bordes de
  la regla. No es evidencia: no decide T1, no decide A3 y no anota la #12.
- **Cuentas:** 9 contactadas, 1 excluida por tener chequeo, 8 que conversaron. 3
  compromisos cuentan (37,5%): en el ensayo daría `failed`. 3 de las 4 que no se
  comprometieron aceptan solo la guía para shoppers → change. Motivos: tiempo de campo 2,
  falta de herramienta 1, no lo ven como problema 1.
- **Es frágil:** con una confirmación tarde que contara, pasa (4 de 8). Con el diseño
  anterior, en el que las parciales contaban, este mismo grupo pasaba (5 de 8).
- **Qué hay que corregir antes de la corrida real:**
  1. Qué pasa si la persona de campo no estuvo en la conversación ni confirmó.
  2. Si "no se comprometen", en la regla de change, incluye a quien confirmó tarde.
  3. Qué regla va primero cuando se cumplen change y discard, y si el motivo se usa
     igual para elegir entre A2 y A1.
  4. Una pregunta de reclutamiento sobre la tasa de devolución, para dejar afuera a las
     agencias que no sienten el problema.
  5. El tiempo de campo, en horas por semana.
- **Lectura junto con T2:**
  [materials/analisis-cruzado-ensayos.md](materials/analisis-cruzado-ensayos.md).
- **Decisión:** ninguna. La corrida real de T1 sigue pendiente, y sus materiales todavía
  no se rearmaron con `/build-solution-test`.

### Segundo ensayo sintético de T2, con la clave revisada (2026-12-21)

- **Provenance:** synthetic. La extracción de tech también es inventada
  ([materials/t2-validacion-en-carga/ensayo-sintetico-2/](materials/t2-validacion-en-carga/ensayo-sintetico-2/)).
  No es evidencia: no decide T2 y no anota la #13.
- **Cuentas:** 440 devoluciones de 6 agencias; muestra de 300. En la ronda 1, el acuerdo
  en los ambiguos fue de 72,1%: se ajustó la clave una vez y, al reclasificar, subió al
  91,8%. (a) = 60,8% (144 de 237) y (b) = 57,7% (79 de 137). En el ensayo daría `passed`.
- **Lo que muestra:** la clave revisada funcionó como se diseñó, y el resultado ya no
  depende de la clasificadora (60,9% contra 60,2%). (a) da 66,5% en las agencias y tipos
  de visita con mínimo y 43,1% sin mínimo. Los datos históricos subestiman lo que
  detectaría el producto con mínimos sugeridos.
- **Qué hay que corregir:** que el pedido de extracción traiga la versión del formulario
  de cada visita, porque el formulario de una marca puede cambiar entre olas.
- **Decisión:** ninguna. La corrida real de T2 sigue pendiente de la extracción de tech.

### Ensayo sintético de T4 (2026-12-21)

- **Provenance:** synthetic. Sin prototipo ni sesiones: 5 participantes sintéticos, uno
  de ellos la persona Rubén
  ([materials/t4-usabilidad-carga/ensayo-sintetico/](materials/t4-usabilidad-carga/ensayo-sintetico/)).
  No es evidencia: no decide T4 y **no verifica la #14**.
- **Cuentas:** falla 1 sesión de 5 (Rubén no encuentra el audio completo y declara "no
  tengo el original"). En el ensayo daría `passed`.
- **Es frágil:** si hubiera un tiempo máximo de 3 minutos por tarea, también fallaría P2
  y serían 2 de 5: refutada. La regla tampoco cuenta como falla confundir "guardado" con
  "enviado" (1 de 5), ni declarar "no tengo el original" en una visita corta (1 de 5).
- **Qué hay que corregir antes de la corrida real:**
  1. Un tiempo máximo por tarea, y que pedir ayuda cuente como falla.
  2. Que responder mal sobre el estado del reporte (T4.4) cuente como falla.
  3. Que una declaración equivocada en T4.6 cuente como falla.
  4. Un prototipo con el selector de archivos real del celular.
- **Para la spec:** "volver a grabar" no sirve después de la visita, y el selector de
  archivos es donde se trabaron los shoppers con poca experiencia digital.
- **Decisión:** ninguna. La corrida real de T4 necesita el prototipo, el reclutamiento y
  que T2 pase.

## Decisión

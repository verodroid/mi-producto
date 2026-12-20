---
opportunity: verificacion-manual-qa
beliefs: "#4 [opportunity: verificacion-manual-qa] [value]"
survey: docs/product/evidence/surveys/2026-12-20-1555-verificacion-manual-qa.md
research: docs/product/evidence/research/2026-12-20-1412-verificacion-manual-qa.md
---

# Guía de entrevista: cómo se revisa un reporte de concesionaria en semana pico

created: 2026-12-20 16:25

- **Objetivos de aprendizaje:**
  1. **Por qué el cruce narrativa–puntaje no escala en semana pico**, reconstruido desde el último episodio real. → Decide si el centro del problema es el cruce o el informe (creencia #4). Viene de "Lo que solo entrevistas pueden explicar" en el research.
  2. **Si el control contra las condiciones y promociones vigentes de la marca es la parte más difícil.** → Pone a prueba el espacio vacío que dejó el research (hallazgo 1): nadie lo ofrece. Define qué alternativas se comparan en `/explore-solutions`.
  3. **Cómo se enteran de los errores que encuentra la marca, de qué tipo son y qué hacen con ellos.** → Decide si los errores de la marca salen del cruce o de otra cosa: datos copiados mal al informe, faltantes, fraude.
- **Perfil de participante:** analistas de QA y gerentes de cuenta que en las últimas 4 semanas revisaron reportes o armaron el informe de una ola de concesionarias, en una agencia en plan Avanzado. Núcleo: las 6 agencias del segmento en Córdoba Capital (personas Natalia Ferreyra y Carolina Bustos). Contraste: 1 o 2 de agencias automotrices de otra plaza (como Joaquín Medina), que se analizan aparte.
- **Modo:** exploración. No se muestra ninguna idea ni prototipo.
- **Duración:** 45 minutos.
- **Idioma:** español, por videollamada, con grabación y consentimiento al inicio.

## Notas para quien entrevista

- **No nombres el problema antes que el participante.** Las palabras "cruce", "inconsistencia", "condiciones de la marca", "IA" y "plan Corporativo" no las usás vos hasta que las diga el participante. Si las decís primero, todo lo que sigue confirma tu marco.
- **Pedí siempre el último caso concreto:** "la última vez", "ese reporte", "esa semana". Si la respuesta es "en general…", llevala a un episodio.
- **No vendas ni expliques Incógnita.** Si piden una funcionalidad, anotala y preguntá: "¿qué hacés hoy en su lugar?".
- **Nunca pidas que comparta pantalla ni que muestre un reporte real.** Los datos son de la marca, y pedirlo cuesta la confianza al principio. Pedí que lo cuente paso a paso.
- **Preguntas por rol:** en el cuerpo, los gerentes de cuenta hacen las variantes marcadas **[GC]**.

## Calentamiento (5 min)

1. Contame qué hacés en la agencia y con qué programas trabajás hoy.
   - Probes: ¿Cuántas marcas o programas de concesionarias? ¿Qué tipo de visitas (salón, test drive, taller, competencia)? ¿Hace cuánto?
2. ¿Cuándo fue la última semana pico que tuviste?
   - Probe: ¿Qué la hizo pico?
   - Fija la fecha del episodio que se usa en el objetivo 1. No sigas hasta tener una fecha.

## Objetivo 1: por qué la revisión no escala en semana pico (15 min)

> **Creencia que se pone a prueba (#4):** el cruce manual de narrativa, puntajes y condiciones es la causa principal de las demoras.
> **Nos equivocamos si:** en el episodio, el tiempo se va sobre todo en otra cosa, como esperar datos del shopper, consultar a otra persona o armar el informe; si el cruce aparece como rápido o rutinario; o si la planilla se usa para el informe y no para revisar.

3. En esa semana, ¿qué fue lo que más te atrasó?
   - Probes: ¿Qué pasó después? ¿Cuánto duró? ¿Cuántos reportes eran? ¿Cuántos días llevó?
   - Si aparecen datos faltantes (fotos, audios, campos): ¿cuánto de esa semana se fue en esperar lo que faltaba y cuánto en revisar lo que había llegado? Es la alternativa que más compite con la creencia #4: medila, no la dejes pasar.
   - **[GC]** En esa semana, ¿qué fue lo que más atrasó el informe, desde que QA empezó a aprobar hasta que le llegó a la marca?
4. Pensá en un reporte de esa semana que te haya llevado mucho más que lo normal. ¿Qué tenía? Contame paso a paso qué hiciste con él.
   - Probes: ¿Qué estabas buscando? ¿Qué mirabas al mismo tiempo (pantallas, archivos, chats)? ¿Cuánto tiempo te llevó? ¿Cómo lo resolviste? ¿Lo aprobaste, lo devolviste o lo consultaste?
   - **[GC]** Un reporte o un hallazgo del informe que te haya llevado mucho más que lo normal.
5. Esa semana, ¿usaste alguna planilla o archivo fuera de la plataforma? ¿Para qué era cada uno?
   - Por cada planilla o archivo: ¿Cuándo lo abrís? ¿Qué columnas tiene? ¿Quién lo armó? ¿Quién lo ve después?
   - Separá las planillas que sirven para **revisar** (cruzar, comparar, hacer seguimiento) de las que sirven para **armar el informe**. Es la distinción que mide este objetivo.
   - No digas "lote" ni "exportar" si el participante no los dice.
6. En una semana así, ¿qué cosas se revisan menos a fondo en el equipo?
   - Probes: ¿Cuál fue la última vez que pasó? ¿Qué pasó después?
   - Pregunta sensible: va en tercera persona para que nadie tenga que defender su estándar. Si igual se pone a la defensiva, no insistas.

## Objetivo 3: los errores que encuentra la marca (8 min)

> **Creencia que se pone a prueba (#4, parte errores):** los errores que encuentra la marca son mayormente de cruce o de condiciones.
> **Nos equivocamos si:** los errores reclamados son sobre todo datos mal copiados al informe, fotos o audios que faltan, plazos o visitas falsas; o si a QA no le llegan los reclamos y nadie sabe de qué tipo son.

7. Contame la última vez que la marca encontró algo mal en un reporte que ya habían aprobado.
   - Probes: ¿Cómo te enteraste? ¿Quién te avisó? ¿Qué era exactamente? ¿Por qué no se vio antes? ¿Qué pasó con el concesionario o con la cuenta? ¿Cambió algo en cómo revisan?
   - Si no le llegan los reclamos: ¿cómo sabés si un reporte que aprobaste estaba bien? Eso solo ya es un hallazgo.
   - **[GC]** ¿Cómo se lo contaste a QA? ¿Cómo se lo explicaste a la marca?
8. ¿Y el reclamo anterior a ese? ¿Qué era?
   - Probes: ¿Cómo te enteraste? ¿Por qué no se vio antes?
   - Un segundo caso concreto vale más que un promedio. La frecuencia por tipo la mide la encuesta (Q8).

## Objetivo 2: las condiciones y promociones de la marca (10 min)

Este objetivo va último porque es el más específico. Antes de abrirlo, anotá si el participante ya mencionó las condiciones o promociones vigentes de la marca **de forma espontánea**. Cuenta como espontánea solo si se cumplen tres cosas:

- apareció en los objetivos 1 o 3,
- como causa de una demora o de un error,
- sin que el entrevistador haya nombrado antes a la marca, sus condiciones o sus promociones.

Anotá en qué pregunta apareció. Las menciones genéricas ("el manual", "los criterios del cliente") no cuentan. **Si no apareció nunca de forma espontánea, eso es evidencia en contra del espacio vacío**, y se anota antes de preguntar.

> **Creencia que se pone a prueba (#4, parte condiciones, y el espacio vacío del research):** controlar el reporte contra las condiciones y promociones vigentes de la marca es una parte difícil y no resuelta del QA automotriz.
> **Nos equivocamos si:** no aparece de forma espontánea; si cuando se pregunta se describe como fácil o como algo que resuelve un manual; o si las condiciones no cambian lo suficiente como para que importe.

9. Cuando revisás un reporte de concesionaria, ¿cómo sabés qué tenía que pasar en esa visita para esa marca, en ese momento?
   - Probes: ¿Dónde está esa información? ¿Quién la mantiene al día? ¿Cada cuánto cambia? ¿Qué pasó la última vez que cambió en medio de una ola?
   - **[GC]** ¿Cómo te llegan los cambios de la marca y cómo se los pasás a QA?
10. *(Si en P7 o P8 ya apareció un caso de condiciones o promociones, pedí otro: "¿Y otro que no sea ese?". Si no hay otro, saltá a P11.)* Contame un reporte en el que no supieras si el concesionario cumplió con lo que pedía la marca. ¿Cómo lo resolviste?
    - Probes: ¿A quién le preguntaste? ¿Cuánto tardó la respuesta? ¿Qué hiciste mientras tanto? ¿Con qué frecuencia te pasa?

## Cierre (5 min)

11. Si pudieras cambiar una sola cosa de cómo se revisan los reportes de concesionarias en tu agencia, ¿cuál sería? ¿Por qué esa?
    - No es una pregunta de diseño: la respuesta muestra qué le duele más al participante. Preguntá qué hace hoy en su lugar.
    - El pedido de funcionalidad que salga acá no cuenta a favor ni en contra de ningún objetivo. Se registra aparte.
12. ¿Hay algo que debería haberte preguntado y no te pregunté?
13. ¿Quién más en tu agencia, o en otra agencia que trabaje con concesionarias, vería esto distinto que vos? ¿Nos pondrías en contacto?
    - Pedí sobre todo a alguien que no esté de acuerdo con el participante, o de otra plaza.

Agradecimiento. Explicá qué se va a hacer con lo que contó y que se analiza en conjunto.

## Plan de reclutamiento

**Fuente principal: el opt-in de la encuesta** [docs/product/evidence/surveys/2026-12-20-1555-verificacion-manual-qa.md](../surveys/2026-12-20-1555-verificacion-manual-qa.md). Los candidatos salen de los canales de su sección Distribución: mensaje en la plataforma y mail directo a las licencias de QA y de gerente de cuenta de las 6 agencias. Son quienes respondieron "Sí" a R2 y pasaron el filtro R1.

- **Orden de prioridad**, según la regla de la encuesta, que distingue por rol:
  1. **Analistas de QA que contradicen la creencia #4:** "Pedir datos faltantes" o "Armar el informe" primero en Q2, planilla solo para el informe o para seguimiento en Q5, o "dato mal copiado" o "faltaba foto o audio" en Q8.
  2. **Gerentes de cuenta que contradicen la creencia #4:** el último error que reclamó la marca (Q8) fue "dato mal copiado en el informe" o "el informe llegó tarde". Su Q2 no cuenta, porque armar el informe es su tarea.
  3. Quienes eligieron "No sé: los reclamos no me llegan" en Q7.
  4. Al final, quienes confirman.
- **Mezcla:** no más de 2 por agencia, para que ninguna agencia domine, con al menos 1 gerente de cuenta y 1 analista con menos de 1 año (Q10).

**Canal propio, solo para lo que la encuesta no cubre (agencias automotrices de otra plaza):** Customer Success contacta a 1 o 2 analistas de cuentas automotrices en plan Avanzado de fuera de Córdoba, por ejemplo AMBA o Mendoza. Es el mismo perfil, filtrado con las preguntas de abajo. Sus entrevistas se analizan aparte, como contraste, y también alimentan la creencia #2 (si el problema se repite fuera de Córdoba). Sesgo: CS elige a quién llama y suele elegir cuentas con buena relación, así que conviene pedirle explícitamente también cuentas con reclamos.

**Filtro, para los candidatos que no vienen de la encuesta:**

1. ¿Cuál es tu rol principal? → descalificar si no es analista de QA ni gerente de cuenta.
2. En las últimas 4 semanas, ¿revisaste reportes o armaste el informe de al menos una ola de concesionarias? → descalificar si "No".
3. ¿Trabajás o trabajaste en Incógnita, o en una empresa que venda software a agencias? → descalificar si "Sí".

**Cantidad:** de 6 a 8 entrevistas en el núcleo de Córdoba (4 a 6 analistas y 2 gerentes de cuenta), más 1 o 2 de otra plaza. Se para antes si las respuestas empiezan a repetirse: la saturación vale más que la cuota.

**Fechas:** reclutar a partir de la primera revisión de la encuesta (2027-01-11). Entrevistar entre el 2027-01-18 y el 2027-02-08, para llegar al plazo de la agenda (2027-02-12).

## Notas del pretest

### 2026-12-20, con Natalia Ferreyra (persona sintética, primary)

Transcripción de la simulación: [2026-12-20-1635-pretest-verificacion-manual-qa.md](../interviews/2026-12-20-1635-pretest-verificacion-manual-qa.md) (`source: synthetic`, `mode: pretest`; no es evidencia).

La simulación duró unos 50–55 minutos, más que los 45 previstos. Cambios aplicados:

- **P2:** se partió la pregunta, que era triple. Ahora pide solo la fecha de la última semana pico, que es el ancla del objetivo 1.
- **P3:** arranca por "qué fue lo que más te atrasó" en lugar de "contame cómo fue". La versión anterior devolvía un proceso genérico. Se sumó un probe para medir el tiempo de espera de datos faltantes contra el de revisión: los audios aparecieron y la guía no tenía cómo medirlos.
- **P4:** se sacó "mostrame". Pedir un reporte real choca con la confidencialidad de la marca. Se agregó una regla en las notas para quien entrevista.
- **P5:** se sacó "lote", que es jerga de Incógnita. Ahora la pregunta va por cada planilla y separa las de revisión de las del informe: la participante tenía dos y los probes asumían una.
- **P6:** pasó a tercera persona. En primera persona la respuesta fue defensiva ("nada, la verdad").
- **P8:** se cortó el "¿cuál se repite más?", que devolvía una suposición. Ahora pide un segundo reclamo concreto. La frecuencia la mide la encuesta.
- **Objetivo 2:** se definió qué cuenta como mención espontánea de condiciones o promociones. La regla anterior dejaba contar menciones provocadas o genéricas.
- **P10:** pasó a ser condicional para no repetir el caso de P7 o P8.
- **P11:** se aclaró que el pedido de funcionalidad no cuenta como evidencia para ningún objetivo.

Lo que se dejó igual a propósito:

- **El orden de los objetivos (1, 3, 2):** la persona trajo el tema de las condiciones en P7 sin que se le nombrara. El orden protege de cebar el tema, y la nueva regla de espontaneidad resuelve la ambigüedad.
- **P11:** queda como cierre, aunque no sirve a ningún objetivo.

Límite: el cambio de P6 a tercera persona es una apuesta. Una persona sintética es más articulada que una participante real, así que no se puede saber si la versión nueva abre más. Revisarlo en las primeras entrevistas reales.

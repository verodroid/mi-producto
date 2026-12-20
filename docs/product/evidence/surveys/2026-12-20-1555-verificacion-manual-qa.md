---
opportunity: verificacion-manual-qa
beliefs: "#4 [opportunity: verificacion-manual-qa] [value]"
---
Claude:
Antes de cargarla en tu herramienta de encuestas:
- Copiá solo lo que ve el respondente: el texto de apertura, el filtro, las preguntas y el opt-in. Dejá en el archivo las líneas > Goal:, la nota para /analyze-survey y toda la sección Distribución, que son internas.
- Completá los datos que faltan: los nombres de las 6 agencias en S1 y un link por canal (?canal=plataforma y ?canal=mail). Puede ser con un parámetro en la URL, un campo oculto o dos copias del formulario. Así el análisis puede separar las respuestas por canal.
- Contá las licencias por rol antes de publicar. Si entre analistas de QA y gerentes de cuenta suman menos de 40, avisale al referente de cada agencia.
- Configurá las preguntas condicionales: Q5 depende de Q4, Q8 depende de Q7, y Q6, Q9 y Q10 se muestran solo a QA. Q9, Q11 y Q12 no son obligatorias.

Próximo paso: mandala el lunes 2026-12-21 por los dos canales y recordala el 2027-01-04. El 2027-01-11, que es la primera revisión, traé la exportación (CSV o pegada) a /analyze-survey junto con este archivo. Los que acepten la conversación son el grupo para reclutar con /design-interview.
# Encuesta: en qué se va el tiempo de QA en semana pico (agencias automotrices)

created: 2026-12-20 15:55

- **Objetivos de aprendizaje:**
  1. **Cuánto pesa cada tarea en semana pico:** cruce narrativa–puntaje, control contra las condiciones y promociones de la marca, datos faltantes del shopper, sospecha de fraude y armado del informe. → Decide si el centro del problema es el cruce (creencia #4) o el informe, o los datos faltantes.
  2. **Para qué se usa la planilla cuando se exporta un lote:** revisar, armar el informe o hacer seguimiento. → Explica el 41% de lotes exportados: si se usa sobre todo para el informe, la creencia #4 se debilita.
  3. **Qué tipo de error reclama la marca en reportes ya aprobados.** → Si los errores son mayormente de cruce o de condiciones, o de otro tipo (datos mal copiados en el informe, faltantes).
  4. **Reclutar entrevistados** para `/design-interview`, priorizando a quienes contradicen la creencia #4.
- **Respondentes:** analistas de QA y gerentes de cuenta de las 6 agencias del segmento (plan Avanzado, 300 o más reportes por mes, al menos 30% automotriz, Córdoba Capital). Personas de referencia: Natalia Ferreyra (primary), Carolina Bustos (gerente de cuenta) y Joaquín Medina (analista novato, fuera del segmento, como contraste).
- **Criterios de filtro:** trabajar en una de las 6 agencias, tener rol de QA o de gerente de cuenta, y haber trabajado en una ola automotriz en los últimos 3 meses.
- **Duración estimada:** 3 preguntas de filtro + 12 preguntas + 3 de opt-in; unos 6 minutos para QA y unos 4 para gerentes de cuenta (se saltean Q6, Q9 y Q10).

## Texto de apertura (para el respondente)

> Estamos estudiando cómo se trabaja la revisión de reportes en las agencias que auditan concesionarias, sobre todo en semana pico. Son unos 6 minutos. Las respuestas se analizan en conjunto, no por persona ni por agencia, y no se comparten con tu agencia ni con tus clientes. No hay respuestas correctas: nos sirve más lo que pasa de verdad que lo que debería pasar.

## Filtro

S1. ¿En qué agencia trabajás? [single choice]
   - {las 6 agencias del segmento, por nombre}
   - Otra
   → descalificar si "Otra"

S2. ¿Cuál es tu rol principal en la agencia? [single choice]
   - Analista de QA o de calidad (reviso, apruebo o devuelvo reportes)
   - Gerente de cuenta (armo el informe y hablo con el cliente)
   - Coordinación de campo
   - Dirección o gerencia de operaciones
   - Otro
   → descalificar si no es "Analista de QA" ni "Gerente de cuenta"
   > Goal: separar los dos segmentos; las preguntas Q6, Q9 y Q10 se muestran solo a QA.

S3. En los últimos 3 meses, ¿trabajaste en alguna ola de un programa de concesionarias automotrices, ya sea revisando reportes o armando el informe? [single choice: Sí / No]
   → descalificar si "No"

## Preguntas

Q1. Pensá en tu última semana pico (lanzamiento, cierre de ola o cierre de trimestre). ¿Cuántas horas, aproximadamente, le dedicaste a revisar reportes o a armar el informe? [single choice]
   - Menos de 10
   - Entre 10 y 20
   - Entre 21 y 30
   - Entre 31 y 40
   - Más de 40
   > Goal 1: el denominador. Da contexto al reparto de Q2 y permite separar a quien está desbordado.

Q2. En esa misma semana, ordená estas tareas de la que más tiempo te llevó a la que menos. [ranking, 5 ítems + escape]
   - Cruzar la narrativa con los puntajes
   - Controlar el reporte contra las condiciones y promociones vigentes de la marca
   - Pedir datos faltantes (fotos, audios, campos) y esperar la corrección del shopper
   - Detectar visitas dudosas (fotos repetidas, narrativas copiadas, audios más cortos que la visita)
   - Armar el resumen o el informe para el cliente
   - [casilla aparte] Lo que más tiempo me llevó no está en la lista: {campo abierto corto}
   > Goal 1: la pregunta central. La creencia #4 se debilita si "Armar el informe" o "Pedir datos faltantes" quedan primeros en la mayoría.

Q3. Pensá en el reporte que más tiempo te llevó esa semana. ¿Qué fue lo que lo hizo lento? [single choice]
   - Narrativa y puntajes que no coincidían
   - Una condición o promoción de la marca que no sabía cómo evaluar
   - Faltaban fotos, audios o datos
   - Sospechaba que la visita no era genuina
   - Tenía que consultar a otra persona (una senior, el gerente de cuenta, el cliente)
   - Otro: {campo abierto}
   > Goal 1: un caso concreto en vez de un promedio, para controlar la respuesta de Q2.

Q4. En el último mes, ¿con qué frecuencia exportaste un lote de reportes a una planilla (Excel, Google Sheets)? [frecuencia, 5 puntos]
   - Nunca
   - 1 o 2 veces en el mes
   - Más o menos una vez por semana
   - Varias veces por semana
   - Todos los días
   > Goal 2.

Q5. *(si en Q4 no respondió "Nunca")* La última vez que exportaste un lote, ¿para qué usaste la planilla? Marcá todo lo que corresponda. [multiple choice]
   - Para cruzar narrativas con puntajes
   - Para comparar con las condiciones o promociones de la marca
   - Para seguir qué reportes estaban pendientes, devueltos o corregidos
   - Para comparar con visitas anteriores (fotos o narrativas repetidas, historial del shopper)
   - Para armar el resumen o el informe para el cliente
   - Para pasárselo a otra persona del equipo
   - Otro: {campo abierto}
   > Goal 2: si "armar el informe" predomina, la exportación no es evidencia del cruce manual.

Q6. *(solo QA)* Cuando revisás un reporte de concesionaria, ¿dónde consultás las condiciones y promociones vigentes de la marca? Marcá todo lo que corresponda. [multiple choice]
   - En el manual o PDF del cliente
   - En mails del cliente o del gerente de cuenta
   - En el chat del equipo (Slack, WhatsApp, Teams)
   - En una planilla propia o del equipo
   - En la plataforma
   - De memoria
   - No suelo controlar condiciones o promociones
   - Otro: {campo abierto}
   > Goal 1: mide si el control de condiciones existe como tarea y cuán disperso está. La investigación de mercado lo señaló como el espacio que nadie cubre.

Q7. En los últimos 3 meses, ¿la marca reclamó un error en algún reporte que ya estaba aprobado, de los que pasaron por vos? [single choice]
   - No
   - Sí, una vez
   - Sí, 2 o 3 veces
   - Sí, más de 3 veces
   - No sé: los reclamos no me llegan
   > Goal 3: "No sé" importa por sí mismo. Si es frecuente, el error de la marca no llega a QA y nadie aprende de él.

Q8. *(si en Q7 respondió "Sí")* Pensá en el último reclamo. ¿Qué tipo de error era? [single choice]
   - Un puntaje que no coincidía con la narrativa
   - Una condición o promoción de la marca mal evaluada
   - Una foto o un audio que faltaba o que no correspondía
   - Una visita dudosa o que no se hizo como se reportó
   - Un dato mal copiado en el informe
   - El informe llegó tarde
   - Otro: {campo abierto}
   > Goal 3: la creencia #4 se debilita si predominan "dato mal copiado en el informe" o "faltaba una foto o un audio".

Q9. *(solo QA)* En semana pico, ¿con qué frecuencia aprobás un reporte sin haber terminado de revisarlo, para no frenar la ola? [frecuencia, 5 puntos, no obligatoria]
   - Nunca
   - Rara vez
   - A veces
   - Seguido
   - Casi siempre
   > Goals 1 y 3: el mecanismo que une la falta de tiempo con el error que encuentra la marca (como Joaquín Medina). Es una pregunta sensible: va sin obligación y después de Q7–Q8.

Q10. *(solo QA)* ¿Cuánto tiempo hace que trabajás revisando reportes de mystery shopping? [single choice]
   - Menos de 1 año
   - Entre 1 y 3 años
   - Más de 3 años
   > Corte: separa novatos de expertos (Joaquín frente a Natalia). Va en el bloque de datos, antes de las abiertas, para no cortar el ritmo.

Q11. ¿Qué es lo más difícil de revisar reportes, o de armar el informe, de una ola de concesionarias en semana pico? [abierta, no obligatoria]
   > Goal 1: la pregunta abierta principal. Aporta temas que las opciones no cubren y candidatos a entrevista.

Q12. ¿Hay algo de la revisión o del informe que hoy hagas fuera de la plataforma? ¿Qué es? [abierta, no obligatoria]
   > Goal 2: completa Q5 con lo que la lista no previó.

## Filtro + opt-in (reclutamiento para entrevistas)

R1. En las últimas 4 semanas, ¿revisaste reportes o armaste el informe de al menos una ola de concesionarias? [Sí / No]
   → no es candidato si "No"

R2. ¿Aceptarías una conversación de 30 minutos sobre cómo trabajás la revisión y el informe? [Sí / No]

R3. *(si en R2 respondió "Sí")* ¿Cómo te contactamos? (nombre y mail o teléfono) [abierta, no obligatoria]

**Para `/analyze-survey` (interno), escrito antes de ver los datos:**

- **Contradictores de la creencia #4, que van primero en las entrevistas:**
  - **Analistas de QA:** ponen "Pedir datos faltantes" o "Armar el informe" en el primer lugar de Q2, marcan solo "armar el informe" o "seguimiento" en Q5, o eligen "dato mal copiado" o "faltaba foto o audio" en Q8.
  - **Gerentes de cuenta:** su Q2 no cuenta, porque armar el informe es su tarea. Cuentan como contradictores si en Q8 el último error que reclamó la marca fue "dato mal copiado en el informe" o "el informe llegó tarde", y no un error de revisión.
- **Umbral de decisión:** Q2, Q3 y Q5 se leen **solo entre analistas de QA**.
  - Si **menos de la mitad** de los analistas pone el cruce narrativa–puntaje o el control de condiciones en el primer lugar de Q2, **y** Q3 muestra el mismo patrón, se propone `weakened` para la creencia #4.
  - Si Q2 y Q3 no coinciden, se le cree a Q3, que es el caso concreto, y el resultado queda como mixto para las entrevistas.
  - Q8, entre todos los roles: si más de la mitad de los errores son "dato mal copiado", "faltaba foto o audio" o "llegó tarde", también se propone `weakened` para la parte de errores.
  - Con n por debajo de 30, el resultado es orientativo y se propone como mucho `weakened`, nunca `contradicted`.
- **Cómo leer Q7:** si más de un tercio responde "No sé: los reclamos no me llegan", la parte de errores no se puede medir con esta encuesta y se lleva a datos propios o a la encuesta a managers de marca.

## Distribución

| Canal | A quién llega | Alcance aprox. | Link |
|---|---|---|---|
| Mensaje en la plataforma web de Incógnita, segmentado a los roles de QA y gerente de cuenta de las 6 cuentas | Analistas que revisan dentro de la plataforma. Subrepresenta a quienes revisan en planillas (el 41% de los lotes) y a los gerentes de cuenta, que casi no entran al flujo de QA. Es un canal propio: sobrerrepresenta a los usuarios más comprometidos y conformes | unknown (como máximo, las 74 licencias del segmento) | `{link}?canal=plataforma` |
| Mail directo a la dirección de cada licencia con rol de QA o de gerente de cuenta en las 6 agencias | Llega también a quienes trabajan fuera de la plataforma. Sobrerrepresenta a quienes leen los mails del proveedor. También es un canal del proveedor: es posible que suavicen las críticas | unknown (como máximo, las 74 licencias del segmento) | `{link}?canal=mail` |

- **Sesgo común:** los dos canales llegan a las mismas personas y vienen de Incógnita. No se va a escuchar a nadie que no sea usuario ni a quien ya dejó de usar la plataforma. Para evitar duplicados, el mail dice "si ya respondiste desde la plataforma, ignorá este mensaje", y en el análisis se deduplica por agencia, rol y antigüedad cuando haya dudas.
- **n objetivo:** 20 analistas de QA (al menos 2 por agencia) y 6 gerentes de cuenta (1 por agencia). Con menos de 30 por segmento, los resultados son orientativos: patrones, no porcentajes con confianza.
- **Chequeo de alcance:** las 74 licencias incluyen coordinadores y otros roles. Si en QA y gerente de cuenta hay entre 40 y 50 personas, llegar a 26 respuestas exige una tasa de respuesta de entre el 50% y el 65%, que es alta para una encuesta. Antes de publicar conviene contar las licencias por rol. Si son menos de 40, avisar al referente de cada agencia (que avise, no que reenvíe), o aceptar un n más bajo y apoyarse más en las entrevistas.
- **Fechas:** sale el lunes 2026-12-21. Recordatorio el 2027-01-04. **Primera revisión: 2027-01-11.** Por los feriados del 24-25/12 y del 31/12-01/01, se esperan pocas respuestas antes del recordatorio.
- **Cierre:** 2027-01-25, o antes si se llega al n objetivo, para analizar antes del plazo de la agenda (2027-01-29).

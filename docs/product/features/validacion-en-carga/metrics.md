---
created: 2026-12-21 17:51
spec: docs/product/features/validacion-en-carga/spec.md
exposure-plan: docs/product/features/validacion-en-carga/exposure-plan.md
level: 1 — El shopper sabe qué se pide y no puede enviar sin el audio ni las fotos obligatorias
status: designed
---

# Métricas de: Validar en la carga (nivel 1)

Revisado para el nivel 1 el 2026-12-21. Las definiciones del nivel 2, que se escribieron antes, están en el anexo y se activan cuando se revele ese nivel.

## Audiencia objetivo
Shoppers que cargaron al menos un reporte para una agencia automotriz sin chequeo de campo antes de QA, durante la ola del nivel 1. Sale del segmento de la spec y de la lectura del nivel 1 en el plan de exposición. Se cuentan personas, no reportes. Un shopper que trabaja para varias agencias entra solo por sus reportes de agencias del segmento.

Las analistas de QA ven en este nivel la marca de faltante declarado y la de visita corta, pero no son la audiencia de estas métricas: la creencia del nivel es sobre el shopper. Lo que reciben (las devoluciones) se lee aparte.

Tamaño: no registrado en ningún archivo. Se calcula al cierre de la ola.

## Frecuencia esperada
Semanal, como `assumption`. La única referencia es la persona sintética Rubén Olivera, que hace entre 6 y 10 visitas por mes (`docs/product/personas/ruben-olivera.md`, synthetic). Ninguna entrevista ni encuesta midió cuántas visitas carga un shopper. Define la ventana semanal de retention.

## Línea de base
Antes de revelar el nivel 1 se guardan, de la ola anterior y para la misma audiencia: la proporción de shoppers que cargan al menos una visita por semana, la tasa de aceptación de visitas y la tasa de devolución por datos faltantes, por motivo. Las usan este nivel y el nivel 2. Sin esa línea de base, retention y la guarda no se pueden leer.

## Acquisition
- **Signal:** la app frena al shopper al menos una vez por audio ausente, audio más corto que el mínimo o fotos obligatorias faltantes por cantidad.
- **Expanded definition:** cuenta cada shopper de la audiencia con al menos un freno de esos motivos en un reporte de una agencia del segmento. El control corre en cada carga, así que "llegar" es que la app lo frene.
- **Calculation:** shoppers con al menos un freno / audiencia objetivo, en la ola del nivel 1.
- **Target:** entre 15% y 50% · **Why:** la banda confirma que el control se dispara. Un valor bajo no es malo en sí. Debajo del 15%, revisar si el evento se registra o si el control no se dispara. Encima del 50%, sospechar mínimos sugeridos demasiado altos o falsos positivos. Referencia `real`: a Luciana le llegaron 31 de 140 reportes sin audio completo (22% por reporte; por shopper debería dar más). La banda es un `assumption`.
- **Events needed:** `control_freno` {shopper_id, agencia_id, reporte_id, pieza_id, motivo = audio_ausente | audio_corto | fotos_faltantes, min_audio_aplicado, duracion_audio, nivel, timestamp}; `reporte_envio_intentado` {shopper_id, agencia_id, reporte_id, tipo_visita, con_senal, timestamp}.

## Activation
- **Signal:** el shopper resuelve un freno agregando lo que faltaba y envía el reporte.
- **Expanded definition:** cuenta cada shopper que, en al menos un reporte, eligió el audio completo de la lista de audios del día o agregó la foto que faltaba, de modo que el reporte pasó el control, y lo envió sin declarar "no tengo el original" en esa pieza.
- **Signal threshold:** al menos un freno resuelto agregando la pieza en la ola · **Why:** es la creencia del nivel 1 y el mecanismo de la hipótesis: el shopper completa lo que falta al enviar porque todavía tiene el original. · **Excludes:** frenar y declarar "no tengo el original"; frenar y no enviar en las 24 horas siguientes; declarar "la visita duró menos". La visita corta no es corregir, y se cuenta aparte porque es la señal de la #16.
- **Calculation:** shoppers activados / audiencia objetivo, en la ola. Se informan también dos conversiones: shoppers activados / shoppers frenados, y reportes frenados que se corrigen / (reportes frenados − reportes con visita corta declarada). La segunda es la que lee el criterio del plan.
- **Target:** al menos el 50% de los shoppers frenados se activa, y al menos el 50% de los reportes frenados (sin contar visitas cortas) se corrige · **Why:** es el criterio de avance del nivel 1. Sobre la audiencia, la activation da como mínimo la mitad de la acquisition (entre 7,5% y 25% con la banda de arriba).
- **Events needed:** `control_freno` (arriba); `pieza_reemplazada` {reporte_id, pieza_id, origen = lista_audios_del_dia | camara | galeria, paso_control, timestamp}; `faltante_declarado` {reporte_id, pieza_id, tipo = sin_original | visita_corta, duracion_declarada, timestamp}; `reporte_enviado` {reporte_id, shopper_id, con_faltante_declarado, timestamp}.

## Retention
- **Signal:** el shopper sigue cargando visitas para la agencia, al menos una por semana, después del primer freno.
- **Expanded definition:** cuenta cada shopper frenado al menos una vez (acquisition) que carga al menos un reporte por semana para agencias del segmento en las semanas siguientes al primer freno, mientras dure la ola. Para un control que frena, "volver" es seguir trabajando con la agencia: es lo que mide la guarda de aceptación.
- **Retention curve:** cohortes por semana del primer freno; cada cohorte se sigue semana a semana hasta el cierre de la ola. Con olas de 2 a 4 semanas, la lectura es direccional.
- **Calculation:** shoppers frenados que cargaron al menos un reporte en cada semana siguiente / audiencia objetivo. Se compara con la misma proporción en la línea de base.
- **Target:** al menos el 60% de la línea de base · **Why:** equivale a la guarda de la hipótesis, del brief y del nivel 1: la aceptación de visitas no baja más de un 40%.
- **Events needed:** `reporte_envio_intentado` (arriba); `visita_asignada`, `visita_aceptada`, `visita_rechazada` {shopper_id, agencia_id, visita_id, timestamp}.

## Satisfaction
- **Instrument:** encuesta de una pregunta dentro de la app, con letra grande · **Question:** "¿Qué tan fácil te resultó resolver lo que faltaba?" (1 a 5) · **When it shows:** justo después de enviar el primer reporte que la app había frenado, una vez por shopper y por ola · **Cut:** 4 o más.
- **Expanded definition:** cuenta cada shopper de la audiencia que respondió 4 o 5. Solo se muestra a quien la app frenó.
- **Calculation:** shoppers con 4 o 5 / audiencia objetivo. La tasa de respuesta y el porcentaje entre quienes responden se informan aparte.
- **Target:** al menos el 60% de quienes responden marca 4 o 5 · **Why:** el shopper tiene que poder resolver el freno sin "quedar mal parado por el celular" (Rubén). Igual que en el nivel 2, para que las dos olas se comparen.
- **Events needed:** `encuesta_mostrada` {shopper_id, reporte_id, timestamp}; `encuesta_respondida` {shopper_id, reporte_id, puntaje, timestamp}.

## Lecturas fuera de AARS
- **Visitas cortas declaradas:** reportes con `faltante_declarado` de tipo visita_corta / reportes de la audiencia. Límite: 30% (#16). Si lo supera, se ajustan los mínimos sugeridos antes de avanzar.
- **"No tengo el original" sobre los frenados:** reportes frenados enviados con `faltante_declarado` de tipo sin_original / (reportes frenados − visitas cortas declaradas). Límite: la mitad (segunda condición de la hipótesis).
- **Devoluciones por audio y por fotos faltantes**, de la plataforma (`devolucion_qa` {reporte_id, agencia_id, motivo, timestamp}), contra la línea de base. Es informativa: la baja del 30% es condición del nivel 2, no del 1, pero es la primera señal de la hipótesis.

## Métricas de negocio
Tal como están declaradas. El overview no tiene una sección de sponsor.
- **Retención en la renovación de las agencias automotrices:** métrica principal del brief de la oportunidad (`docs/product/opportunities/reportes-incompletos-qa/brief.md`). Lee la #9 [viability]. No se puede leer en una ola.
- **Tasa de aceptación de visitas de los shoppers:** métrica de guarda del brief y de la hipótesis. La lee retention.

## Conciliación con el plan de exposición
- **Avanzar si al menos la mitad de los reportes frenados se corrigen y se envían sin declarar "no tengo el original" (sin contar visitas cortas):** lo lee activation, en la conversión de reportes (objetivo ≥ 50%), y la lectura de "no tengo el original" sobre los frenados.
- **Avanzar si la aceptación de visitas no baja más de un 40%:** lo lee retention (objetivo ≥ 60% de la línea de base).
- **Frenar si más de la mitad de los frenados se envían con "no tengo el original":** la lectura de "no tengo el original" sobre los frenados, fuera de AARS.
- **Frenar si la aceptación de visitas baja más de un 40%:** retention.
- **Si las visitas cortas declaradas superan el 30%, ajustar los mínimos antes de avanzar:** la lectura de visitas cortas, fuera de AARS.
- **Condición para pasar al nivel 2, el test técnico de metadatos (#15):** no es una métrica de uso; se lee en el archivo de tests.

---

## Anexo: definiciones para el nivel 2

Escritas el 2026-12-21, antes que las del nivel 1. Cuando se revele el nivel 2, este archivo se revisa con ellas y vuelve a `designed`.

### Audiencia objetivo
Shoppers que cargaron al menos un reporte con fotos obligatorias para una agencia automotriz sin chequeo de campo antes de QA, durante la ola del nivel 2. Sale del segmento de la spec y de la lectura del nivel 2 en el plan de exposición. Se cuentan personas, no reportes. Un shopper que trabaja para varias agencias entra solo por sus reportes de agencias del segmento.

Las analistas de QA no son la audiencia de este nivel: el nivel 2 no les muestra nada nuevo. Lo que reciben (las devoluciones) se lee aparte, como resultado de la hipótesis.

Tamaño: no registrado en ningún archivo. Se calcula al cierre de la ola.

### Frecuencia esperada
Semanal, como `assumption`. La única referencia es la persona sintética Rubén Olivera, que hace entre 6 y 10 visitas por mes (`docs/product/personas/ruben-olivera.md`, synthetic). Ninguna entrevista ni encuesta midió cuántas visitas carga un shopper. Define la ventana semanal de retention.

### Acquisition
- **Signal:** la app frena al shopper al menos una vez por una foto obligatoria sin fecha ni hora.
- **Expanded definition:** cuenta cada shopper de la audiencia con al menos un freno por foto sin fecha en un reporte de una agencia del segmento. El control corre en cada carga, así que "llegar" a esta funcionalidad es que la app lo frene.
- **Calculation:** shoppers con al menos un freno por foto sin fecha / audiencia objetivo, en la ola del nivel 2.
- **Target:** entre 10% y 40% · **Why:** acá un valor bajo no es malo. La banda confirma que el control se dispara. Debajo del 10%, revisar si el evento se registra o si el control no se dispara. Encima del 40%, sospechar falsos positivos con fotos de cámara o de galería que la app no lee bien (#15). La referencia son las 18 de 120 fotos sin fecha de Daniela, que se cuentan por foto y no por shopper: es un `assumption`.
- **Events needed:** `control_freno` {shopper_id, agencia_id, reporte_id, pieza_id, motivo = foto_sin_fecha, nivel, timestamp}; `reporte_envio_intentado` {shopper_id, agencia_id, reporte_id, tipo_visita, con_fotos_obligatorias, con_senal, timestamp}.

### Activation
- **Signal:** el shopper resuelve un freno por foto sin fecha reemplazando la foto por una con fecha, y envía el reporte.
- **Expanded definition:** cuenta cada shopper que, en al menos un reporte, reemplazó una foto frenada por otra que pasó el control, y envió ese reporte sin declarar "no tengo el original" en esa foto.
- **Signal threshold:** al menos un freno resuelto con reemplazo en la ola · **Why:** es la creencia del nivel 2 y el mecanismo de la hipótesis: el shopper completa lo que falta en el momento de enviar porque todavía tiene el original. · **Excludes:** frenar y declarar "no tengo el original"; frenar y no enviar en las 24 horas siguientes; volver a elegir otra copia sin fecha sin llegar a resolver el freno.
- **Calculation:** shoppers activados / audiencia objetivo, en la ola. Se informan también dos conversiones: shoppers activados / shoppers frenados, y fotos reemplazadas / fotos frenadas. La segunda es la que lee el criterio del plan.
- **Target:** al menos el 50% de los shoppers frenados se activa, y al menos el 50% de las fotos frenadas se reemplaza · **Why:** es el criterio de avance del nivel 2. Sobre la audiencia, la activation da como mínimo la mitad de la acquisition (entre 5% y 20% con la banda de arriba).
- **Events needed:** `control_freno` (arriba); `pieza_reemplazada` {reporte_id, pieza_id, origen = camara | galeria, paso_control, timestamp}; `faltante_declarado` {reporte_id, pieza_id, tipo = sin_original | visita_corta, timestamp}; `reporte_enviado` {reporte_id, shopper_id, con_faltante_declarado, timestamp}.

### Retention
- **Signal:** el shopper sigue cargando visitas para la agencia, al menos una por semana, después del primer freno.
- **Expanded definition:** cuenta cada shopper frenado al menos una vez (acquisition) que carga al menos un reporte por semana para agencias del segmento en las semanas siguientes al primer freno, mientras dure la ola. Para un control que frena, "volver" es seguir trabajando con la agencia: es lo que mide la guarda de aceptación de la hipótesis.
- **Retention curve:** cohortes por semana del primer freno; cada cohorte se sigue semana a semana hasta el cierre de la ola. Con olas de 2 a 4 semanas habrá pocas cohortes y cortas: la lectura es direccional.
- **Calculation:** shoppers frenados que cargaron al menos un reporte en cada semana siguiente / audiencia objetivo. Se compara con la misma proporción, entre los shoppers de la audiencia, en la ola anterior al nivel 1.
- **Target:** al menos el 60% de la línea de base · **Why:** equivale a la guarda de la hipótesis y del brief: la aceptación de visitas no baja más de un 40% contra la ola anterior.
- **Events needed:** `reporte_envio_intentado` (arriba); `visita_asignada`, `visita_aceptada`, `visita_rechazada` {shopper_id, agencia_id, visita_id, timestamp}, para leer la aceptación junto con la carga.

### Satisfaction
- **Instrument:** encuesta de una pregunta dentro de la app, con letra grande · **Question:** "¿Qué tan fácil te resultó resolver lo que faltaba?" (1 a 5) · **When it shows:** justo después de enviar un reporte que la app había frenado, una vez por shopper y por ola · **Cut:** 4 o más.
- **Expanded definition:** cuenta cada shopper de la audiencia que respondió 4 o 5. Solo se muestra a quien la app frenó.
- **Calculation:** shoppers con 4 o 5 / audiencia objetivo. La tasa de respuesta y el porcentaje entre quienes responden se informan aparte.
- **Target:** al menos el 60% de quienes responden marca 4 o 5 · **Why:** el shopper tiene que poder resolver el freno sin "quedar mal parado por el celular" (Rubén). Sobre la audiencia da, aproximadamente, 0,6 × acquisition × tasa de respuesta.
- **Events needed:** `encuesta_mostrada` {shopper_id, reporte_id, timestamp}; `encuesta_respondida` {shopper_id, reporte_id, puntaje, timestamp}.

### Métricas de negocio
Tal como están declaradas. El overview no tiene una sección de sponsor.
- **Retención en la renovación de las agencias automotrices:** métrica principal del brief de la oportunidad (`docs/product/opportunities/reportes-incompletos-qa/brief.md`). Lee la #9 [viability]. No se puede leer en una ola: se lee en la renovación.
- **Tasa de aceptación de visitas de los shoppers:** métrica de guarda del brief, la misma que la guarda de la hipótesis. La lee retention.
- **Fuera de AARS, el resultado de la hipótesis:** la tasa de devolución por datos faltantes de las agencias del segmento, de la plataforma (`devolucion_qa` {reporte_id, agencia_id, motivo, timestamp}), contra la última ola antes del nivel 1.

### Conciliación con el plan de exposición
- **Avanzar si al menos la mitad de las fotos frenadas por falta de fecha se reemplazan:** lo lee activation, en la conversión fotos reemplazadas / fotos frenadas (objetivo ≥ 50%).
- **Avanzar si la devolución por datos faltantes baja al menos un 30% contra la última ola antes del nivel 1:** **ninguna métrica AARS lo lee.** Lo lee la tasa de devolución de la plataforma, que figura arriba como resultado de la hipótesis.
- **Frenar si menos de la mitad de las fotos frenadas se reemplazan:** activation, la misma conversión.
- **Frenar si la baja de devoluciones es menor al 30%:** la tasa de devolución, fuera de AARS.
- **Avanzar si la aceptación de visitas no baja más de un 40%, y frenar si baja más** (sumado al nivel 2 del plan el 2026-12-21 17:51): la lee retention (objetivo ≥ 60% de la línea de base).
- **Segunda condición de la hipótesis, "no tengo el original" en más de la mitad de los frenados:** la lee la exclusión de activation (`faltante_declarado` con tipo sin_original sobre los frenos).

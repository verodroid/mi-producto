# Plan de exposición: Validar en la carga
created: 2026-12-21 16:29

Spec: [spec.md](spec.md) · Mecanismo: **incremental** (elegido por la usuaria)

## Hipótesis que resuelve

Tomada sin cambios de la spec:

> Creemos que, en las agencias automotrices sin chequeo de campo antes de QA, los shoppers van a completar el audio y las fotos que faltan en el momento de enviar cuando la app se los pide, porque en ese momento todavía tienen el archivo original y quieren que no les rechacen el reporte. Así, las devoluciones por datos faltantes que recibe QA van a bajar al menos un 30% de una ola a la siguiente.
> Estamos equivocados si, en la primera ola con la funcionalidad, la tasa de devolución por datos faltantes de esas agencias baja menos de un 30% contra la ola anterior, o si los shoppers marcan "no tengo el original" en más de la mitad de los reportes que el control frenó, sin contar las visitas cortas declaradas, o si la tasa de aceptación de visitas de los shoppers en esas agencias baja más de un 40% contra la ola anterior.

## Secuencia de creencias

1. **Los shoppers corrigen el audio y la cantidad de fotos cuando la app los frena**, en lugar de declarar que no tienen el original o de dejar de aceptar visitas. Si no se cumple, nada de lo que sigue importa: el control solo traba al shopper.
2. **Los shoppers reemplazan la foto sin fecha por el original cuando la app les explica por qué.** Es la parte en la que menos se recupera según el ensayo sintético de T2, y depende de que la app pueda leer la fecha de las fotos de galería (#15). Con esta creencia, el control al enviar queda completo y se puede medir la baja del 30%.
3. **Las analistas usan el conteo de faltantes declarados por shopper para actuar sobre los que más declaran.** Sostiene la segunda condición de la hipótesis en el tiempo. Sin el conteo, la salida "no tengo el original" se puede volver la salida fácil.
4. **Las analistas encuentran útil la marca de fecha distinta para decidir.** Es la parte que ataca el fraude con fotos de otro día. Tiene menos peso en la hipótesis y se puede posponer sin afectar a las anteriores.

## Niveles

### Nivel 1 — El shopper sabe qué se pide y no puede enviar sin el audio ni las fotos obligatorias

- **Qué se revela:**
  - para el shopper: los requisitos de la visita al abrirla, con el mínimo de audio sugerido por la plataforma o el que haya ajustado la agencia; los tres estados del reporte; el freno al enviar sin audio, con el audio más corto que el mínimo o con fotos faltantes por cantidad; la lista de audios grabados el día de la visita, con su duración, para reemplazar el audio sin entrar a carpetas; el aviso "Todavía no se envió" mientras el reporte no sale; las opciones "no tengo el original" y "la visita duró menos";
  - para la analista: la marca de faltante declarado y la de visita corta, con las dos duraciones.
  - Todavía no se ve: el control de fecha y hora de las fotos, el aviso de fecha distinta y el conteo por shopper.
- **Historias de la spec:** "Audio completo antes de enviar", "Fotos obligatorias completas" y "Saber qué se pide y en qué estado está el reporte", enteras; "Faltantes declarados por el shopper", sin el conteo por shopper.
- **Creencia:** los shoppers corrigen el audio y la cantidad de fotos cuando la app los frena.
- **Audiencia:** todas las agencias y sus shoppers (mecanismo incremental). La lectura se hace sobre las agencias automotrices sin chequeo de campo antes de QA.
- **Duración:** una ola completa (de 2 a 4 semanas).
- **Validación:**
  - **Avanzar si** al menos la mitad de los reportes frenados se corrigen y se envían sin declarar "no tengo el original" (sin contar las visitas cortas declaradas), y la aceptación de visitas no baja más de un 40% contra la ola anterior.
  - **Frenar si** más de la mitad de los frenados se envían con "no tengo el original", o si la aceptación de visitas baja más de un 40%. Si las visitas cortas declaradas superan el 30% de los reportes, se ajustan los mínimos sugeridos antes de avanzar (#16).

### Nivel 2 — La app pide fotos con fecha y hora, y explica lo de WhatsApp

- **Qué se revela:** todo lo del nivel 1, más el freno cuando una foto obligatoria no tiene fecha ni hora, con el mensaje de que las fotos reenviadas por WhatsApp la pierden y la opción de elegir otra de la cámara o de la galería.
  - Todavía no se ve: el aviso de fecha distinta ni el conteo por shopper.
- **Historias de la spec:** "Fotos con fecha y hora", entera.
- **Creencia:** los shoppers reemplazan la foto sin fecha por el original cuando la app les explica por qué.
- **Audiencia:** todas las agencias y sus shoppers; lectura sobre las agencias automotrices sin chequeo de campo.
- **Duración:** una ola completa.
- **Validación:**
  - **Avanzar si** al menos la mitad de las fotos frenadas por falta de fecha se reemplazan por una con fecha, la tasa de devolución por datos faltantes de esas agencias baja al menos un 30% contra la última ola antes del nivel 1, y la aceptación de visitas no baja más de un 40% contra la ola anterior.
  - **Frenar si** menos de la mitad de las fotos frenadas se reemplazan: la versión a probar avisa al sacar o al elegir la foto, junto con la guía para shoppers de A3. También se frena si la baja de devoluciones es menor al 30%: en ese caso la hipótesis no se sostiene y se revisa la decisión de A1 en el archivo de soluciones. Y se frena si la aceptación de visitas baja más de un 40%.

### Nivel 3 — La analista ve cuántas veces declaró cada shopper "no tengo el original"

- **Qué se revela:** todo lo anterior, más el conteo de declaraciones de cada shopper en las últimas 3 olas ("no tengo el original" y "visita corta", por separado), al lado de la marca de faltante declarado. El shopper no lo ve.
  - Todavía no se ve: el aviso de fecha distinta.
- **Historias de la spec:** "Faltantes declarados por el shopper", el criterio del conteo por shopper, que completa la historia.
- **Creencia:** las analistas usan el conteo para actuar sobre los shoppers que más declaran.
- **Audiencia:** las analistas de QA de todas las agencias; lectura sobre las automotrices sin chequeo de campo.
- **Duración:** dos olas: una para que el conteo se acumule y otra para ver el efecto.
- **Validación:**
  - **Avanzar si** las declaraciones de "no tengo el original" y de "visita corta" de los shoppers que más declaran (el 10% de arriba de la ola anterior) bajan al menos un 30% en la ola siguiente, y la mayoría de las analistas del segmento consultadas al cierre dice que dejó de llevar su planilla de shoppers a vigilar.
  - **Frenar si** esas declaraciones no bajan, o si la proporción de frenados que se envían con "no tengo el original" supera la mitad. Eso querría decir que el conteo no alcanza para controlar la salida fácil.

### Nivel 4 — Aviso y marca cuando la foto es de otro día

- **Qué se revela:** todo lo anterior, más el aviso al shopper ("Esta foto parece de otro día…", sin la fecha detectada), la marca para la analista con las dos fechas una al lado de la otra y el filtro de marcados en la cola de revisión.
- **Historias de la spec:** "Fecha de la foto distinta de la fecha de la visita", entera.
- **Creencia:** las analistas encuentran útil la marca de fecha distinta para decidir.
- **Audiencia:** todas las agencias, sus shoppers y sus analistas; lectura sobre las automotrices sin chequeo de campo.
- **Duración:** una ola completa.
- **Validación:**
  - **Avanzar si** al menos el 20% de los reportes con una foto marcada terminan devueltos o anulados, o con la foto reemplazada, y la mayoría de las analistas consultadas dice que usa el filtro de marcados.
  - **Frenar si** más del 80% de los reportes marcados se aprueban sin cambios: la marca es ruido. Se revisa el margen de horario antes de seguir mostrándola.

## Historias y condiciones de avance

| Paso | Historias que se suman | Qué tiene que pasar para avanzar |
|---|---|---|
| Antes del nivel 1 | — | T2 pasa con datos reales (#13); T4, el test de usabilidad, pasa (#14); están definidos los mínimos de audio sugeridos (#16) |
| Nivel 1 → 2 | Audio completo antes de enviar · Fotos obligatorias completas · Saber qué se pide y en qué estado está el reporte · Faltantes declarados (sin el conteo) | Al menos la mitad de los frenados se corrigen sin declarar "no tengo el original"; la aceptación de visitas no baja más de un 40%; el test técnico de metadatos de fotos de galería (#15) pasó |
| Nivel 2 → 3 | Fotos con fecha y hora | Al menos la mitad de las fotos frenadas por falta de fecha se reemplazan; la devolución por datos faltantes baja al menos un 30% contra la ola anterior al nivel 1 (condición principal de la hipótesis); la aceptación de visitas no baja más de un 40% |
| Nivel 3 → 4 | Faltantes declarados: conteo por shopper | Las declaraciones del 10% de shoppers que más declaran bajan al menos un 30%; la mayoría de las analistas deja su planilla de shoppers a vigilar; los frenados con "no tengo el original" siguen debajo de la mitad |
| Nivel 4 (se mantiene) | Fecha de la foto distinta de la fecha de la visita | Al menos el 20% de los reportes con foto marcada terminan devueltos, anulados o con la foto reemplazada, y la mayoría de las analistas usa el filtro |

Antes de revelar el nivel 1 hay que confirmar que la plataforma registra los datos de estas condiciones: frenos, correcciones antes de enviar, declaraciones por tipo y aceptación de visitas.

## Mecanismo de revelado

Se eligió incremental: cada nivel se libera completo a todas las agencias a medida que se construye. Encaja bien con los shoppers, que trabajan para varias agencias y ven en todas la misma app. Pero tiene dos costos:
- **No hay manera de limitar un nivel al segmento.** Los controles llegan también a las agencias con chequeo de campo y a las de otros rubros, donde no siempre hay audio. La lectura filtra el segmento, pero el impacto no se puede filtrar.
- **No hay grupo de control.** Cada comparación es de una ola contra la anterior, así que la estacionalidad (picos de fin de mes, campañas de las marcas) puede confundirse con el efecto.

Además, incremental supone que quien desarrolla mantiene el contexto entre una iteración y la siguiente.

## Validaciones en paralelo

- **T2 (#13), antes del nivel 1.** Es la condición para empezar. Si (a) no se cumple, el plan no arranca y se reabre A4. Si (a) se cumple y (b) no, el nivel 1 cambia a un aviso al grabar o al sacar la foto, en vez de un freno al enviar.
- **Test de usabilidad con 5 shoppers (#14), antes del nivel 1.** Tiene que incluir una carga sin señal. Es el siguiente paso previsto en T2.
- **Test técnico de metadatos de fotos de galería, sin conexión (#15), antes del nivel 2.**
- **Valores de los mínimos sugeridos (#16), antes del nivel 1.** Hay valores de partida en la spec (test drive 20 min; taller, salón y competencia 10 min). Antes del nivel 1 se ajustan con el percentil 10 de la duración de los audios de reportes aprobados por tipo de visita, de la misma extracción de T2, y se usa el valor más bajo.
- **Retención (#9).** Cruzar la tasa de devolución con las bajas y los cambios a un plan menor. Ningún nivel lo prueba.
- **A3 en paralelo (T1 y T3).** Si las agencias adoptan el chequeo manual, la funcionalidad compite con algo gratis, y su ventaja es no usar tiempo de campo.
- **Privacidad.** El conteo por shopper es un dato sobre el desempeño de trabajadores freelance, y se ve solo dentro de cada agencia. Conviene una revisión legal antes del nivel 3.

## Preguntas abiertas para el equipo de producto

- ¿Hace falta un interruptor por cuestionario o por agencia, para que las agencias de otros rubros desactiven el control de audio? En la práctica, sería un flag dentro del mecanismo incremental: lo decide ingeniería.
- ¿La plataforma registra cuándo un shopper acepta o rechaza una visita asignada? Sin ese dato no se puede leer la guarda de aceptación.
- ¿La plataforma ya guarda el motivo de cada devolución con el mismo detalle en todas las olas? La condición previa de T2 dice que sí; hay que confirmar que alcanza para comparar antes y después de cada nivel.
- Con olas de 2 a 4 semanas y el nivel 3 de dos olas, el plan dura entre 3 y 5 meses. ¿Hay alguna fecha que obligue a acortarlo?
- ¿Quién consulta a las analistas al cierre de los niveles 3 y 4, y con qué preguntas?

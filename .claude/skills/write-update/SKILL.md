---
name: write-update
description: Redacta un update corto del trabajo de producto para una persona de la empresa que construye el producto (CEO, dirección, Legal, Marketing, Ingeniería, Finanzas, Customer Success, un sponsor), a partir de lo que está guardado en la carpeta de producto del repo (overview, oportunidades, pruebas de solución, specs, planes de exposición, análisis de métricas y de feedback). Úsala siempre que el usuario quiera contarle a alguien interno cómo va una apuesta, un test o una funcionalidad, o pedirle una decisión, un recurso o una aprobación, aunque no diga "update": "armame algo para mandarle al CEO", "qué le digo a Legal sobre esto", "resumen para dirección", "mail de avance para ingeniería", "status para el comité", "write an update for my VP". No es para comunicar a usuarios o clientes finales ni para escribir la spec.
---

# write-update

Escribe un update para **una persona de la empresa** que construye el producto, con lo que necesita para decidir o para quedarse tranquila. No es un informe de todo lo que se hizo: es lo que a esa persona le cambia algo, dicho de forma que lo entienda sin conocer la jerga del equipo.

El update sale de los archivos de producto del repo. Esa es su fuerza (lo que dice se puede rastrear) y su límite: lo que no está en los archivos no entra en el update.

## 1. Encontrar la carpeta de producto

Busca, en este orden:
1. Una ubicación declarada en el `CLAUDE.md` o el `AGENTS.md` del repo.
2. `docs/product/`.
3. `product/` en la raíz del repo.

Si no hay ninguna, dilo en una línea y no escribas nada: sin archivos de producto no hay de dónde sacar el update. En el resto de esta skill, `{producto}` es la carpeta encontrada.

## 2. Preguntar, de a una pregunta

Haz tres preguntas, **una por vez**, y espera la respuesta antes de la siguiente: cada respuesta cambia las opciones de la que sigue (lo que se le pide a Legal no es lo que se le pide al CEO). Si hay una herramienta para preguntar con opciones (por ejemplo `AskUserQuestion`), úsala; si no, escribe la pregunta con opciones numeradas. Siempre deja la posibilidad de escribir una respuesta propia.

Antes de preguntar, echa un vistazo rápido a `{producto}` (el overview y los nombres de las carpetas de `opportunities/` y `features/`) para que las opciones de ejemplo hablen de lo que hay en el repo, no de algo genérico.

Si el pedido del usuario ya responde alguna pregunta ("un update para el CEO, le pido presupuesto, cortito"), no la repitas: confirma lo que entendiste en una línea y pregunta solo lo que falta.

**Pregunta 1. Para quién es y qué decide o qué le preocupa.** Opciones de ejemplo, adaptadas al repo:
- CEO o dirección: si seguimos invirtiendo en esta apuesta.
- Legal o privacidad: qué datos de personas toca y qué riesgo trae.
- Marketing: qué se puede contar a clientes y cuándo.
- Ingeniería: qué hay que construir, qué no, y con qué certeza.
- Otra persona (escribirla).

Si hay más de una funcionalidad u oportunidad en el repo y la respuesta no deja claro de cuál se habla, pregúntalo junto con esta.

**Pregunta 2. Qué le pedimos.** Opciones: una decisión, un recurso (gente, tiempo, presupuesto, datos), una aprobación, o nada (solo informar). Cada opción con un ejemplo concreto sacado del repo para esa audiencia (por ejemplo, para Ingeniería: "un recurso: que tech haga la extracción de datos que espera el test").

**Pregunta 3. Qué largo.** Opciones:
- Dos minutos de lectura, hasta 250 palabras (por defecto, recomendado).
- Un minuto, hasta 120 palabras.
- Cinco minutos, hasta 600 palabras.

## 3. Leer los archivos

Lee lo que exista de esta lista para la funcionalidad u oportunidad elegida. Si algo no existe, sigue sin eso: no lo reemplaces con suposiciones.

- `{producto}/overview.md`: qué es el producto, el segmento y el registro de creencias (lo que se cree y todavía no se probó).
- `{producto}/opportunities/{oportunidad}/brief.md`: el problema y la métrica de negocio que se quiere mover.
- `{producto}/opportunities/{oportunidad}/solutions.md` y `solution-tests.md`: qué alternativas se compararon, qué se probó y con qué resultado.
- `{producto}/features/{funcionalidad}/spec.md`: la apuesta (la hipótesis y qué la refutaría).
- `{producto}/features/{funcionalidad}/exposure-plan.md`: en qué orden se muestra y qué tiene que pasar para avanzar.
- `{producto}/features/{funcionalidad}/metrics.md` y los análisis en `features/{funcionalidad}/reviews/`: métricas definidas y, si hay, medidas.
- Análisis de feedback y de evidencia en `{producto}/evidence/insights/` que la spec o la oportunidad citen.

Mientras lees, anota de cada dato **de dónde sale y qué tan firme es**. Los archivos suelen marcarlo (`real`, `synthetic`, `survey`, `secondary`, `assumption`, "ensayo"). Ese origen viaja con el dato hasta el update, porque una persona que decide con un número tiene que saber si el número es de clientes reales o un ensayo con datos inventados.

## 4. Escribir el update

### Estructura

Cuatro partes, con estos títulos en el idioma de la conversación (en español: "Qué creíamos", "Qué aprendimos", "Qué decidimos", "Qué pedimos"). Arriba, una línea con el asunto, que diga de qué se trata y qué se pide.

1. **Qué creíamos.** La apuesta en una o dos líneas, en palabras de negocio: qué problema, para quién, y qué esperábamos que pasara.
2. **Qué aprendimos.** Solo los resultados que le importan a esta persona, con números cuando los hay. Cada dato dice su origen en palabras simples: "dato real, 12 entrevistas", "encuesta a 26 analistas", "ensayo con datos inventados, no prueba nada", "estimación nuestra, sin datos". Si todavía no hay resultados reales, dilo así: es información para quien decide, no un fracaso del update.
3. **Qué decidimos.** Qué hacemos ahora y por qué, en dos o tres líneas. Si la decisión depende de algo que todavía no pasó, nombra qué y cuándo.
4. **Qué pedimos.** Un pedido concreto, a esta persona, con fecha ("que tech haga la extracción antes del 15 de enero"). Si el usuario eligió no pedir nada, escribe que no se pide nada por ahora.

### Criterios

- **Para quien lee, no para quien escribe.** Antes de incluir un dato, pregúntate si esta persona decide distinto por saberlo. Al CEO le importa si la apuesta mueve el negocio; a Legal, qué datos de personas se tocan; a Ingeniería, qué se construye y qué tan firme es. El esfuerzo del equipo no es un resultado.
- **Los resultados malos se dicen, con lo que hacemos con ellos.** Un update que esconde lo que no funcionó se descubre en la segunda reunión y le quita crédito a todos los que vengan. Si algo falló o quedó flojo, dilo en la misma frase que su consecuencia: "no alcanzó el umbral; por eso no avanzamos al siguiente paso y probamos otra versión".
- **Lo sintético nunca se presenta como resultado.** Un ensayo con datos inventados, una persona sintética o un panel simulado sirven para preparar una prueba, no para probar algo. Si aparecen, van como "ensayamos la prueba con datos inventados para detectar fallas", nunca como "el 60% de los shoppers...".
- **Sin jerga del equipo.** Reemplaza o explica en pocas palabras los términos internos: los nombres de los tests (T1, T2), los números de creencias (#13), "spec", "nivel de exposición", "activation", "acquisition", "segmento", "provenance", "ola", "sintético". La regla: si la persona tendría que preguntar qué significa, cámbialo.
- **No inventes.** Ni números, ni fechas, ni decisiones que no estén en los archivos o que el usuario no haya dicho. Si para el pedido hace falta una fecha y no está, pregúntala al usuario en lugar de ponerla.
- **Respeta el largo.** Cuenta las palabras del update (sin la línea de asunto). Si se pasa, recorta primero lo que menos le importa a esta persona.

### Ejemplo de tono (ilustrativo, no es de ningún repo)

> **Asunto:** Control de fotos en la app: ¿seguimos? Necesito tu OK para usar datos de clientes.
>
> **Qué creíamos.** Que si la app avisa al instante cuando falta una foto, las agencias reciben menos reportes incompletos.
>
> **Qué aprendimos.** En 12 entrevistas reales, la mitad de la semana pico se va en perseguir fotos y audios. Todavía no medimos si el aviso lo resuelve: solo ensayamos la prueba con datos inventados, y eso no prueba nada.
>
> **Qué decidimos.** No construir nada hasta medir con datos reales cuántas devoluciones se habrían evitado.
>
> **Qué pedimos.** Tu aprobación, antes del 10 de enero, para analizar los motivos de devolución de las últimas tres olas.

## 5. Mostrar y esperar el OK

Muestra el borrador **completo** en la conversación, con debajo:
- el conteo de palabras y el límite elegido;
- los archivos de los que salió cada parte;
- lo que buscaste y no estaba (por ejemplo, "no hay análisis de métricas: la funcionalidad no se lanzó").

No guardes nada hasta que el usuario diga que está bien. Ajusta lo que pida y vuelve a mostrar el borrador completo.

## 6. Guardar

Con el OK, guarda en `{producto}/comms/{AAAA-MM-DD}-{audiencia}.md`, con la fecha de hoy y la audiencia en minúsculas y con guiones (`2027-01-08-ceo.md`, `2027-01-08-legal.md`). Si ya existe un archivo con ese nombre, agrega un sufijo (`-2`) en lugar de pisarlo. Crea `comms/` si no existe.

Arriba del update, un encabezado corto:

```markdown
---
created: {AAAA-MM-DD HH:MM}
audiencia: {quién y qué decide}
pedido: {decisión | recurso | aprobación | nada}: {el pedido en una línea}
fuentes:
  - {archivos leídos}
---
```

No modifiques ningún otro archivo de producto: el update cuenta lo que hay, no lo cambia.

Al cerrar, si en la sesión hay una skill para que un stakeholder lea el documento en personaje (por ejemplo, una crítica de stakeholders), ofrece en una línea correrla antes de enviar.

## Idioma

Todo en el idioma de la conversación: las preguntas, el update y el mensaje de cierre. Las citas textuales de entrevistas quedan en su idioma original.

# Validar en la carga
created: 2026-12-21 15:33

## Problema
En las agencias automotrices donde nadie controla que el reporte esté completo antes de QA, la analista recibe audios cortados y fotos sin fecha, los devuelve, espera al shopper a través del coordinador y, cuando el reporte vuelve, lo lee entero otra vez. En semana pico eso se lleva la mitad de la semana y lleva el cierre de la ola hasta el último reporte que vuelve. El problema nace en el celular del shopper, en el momento en que todavía tiene el archivo original, y hoy nadie lo detecta ahí.

> Evidencia: "De los 140 reportes de la japonesa, 31 me llegaron sin audio o con el audio cortado a los dos minutos. Y un audio de test drive que dura dos minutos no sirve, la visita dura cuarenta." — Luciana (Mirada Sur), `docs/product/evidence/interviews/2027-01-18-luciana-paz.md`
> Evidencia: "WhatsApp le borra los datos a la foto. Entonces me llega una foto del salón que no tiene ni fecha ni hora ni nada." — Daniela (Vértice), `docs/product/evidence/interviews/2027-01-26-daniela-moyano.md`; 18 de 120 fotos esa semana.
> Evidencia: el 54% de los analistas pone primero la espera por datos faltantes en semana pico (`survey`, n = 26), `docs/product/evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md`.
> Evidencia: "Miré que tuviera fecha, no cuál." — Daniela (Vértice), sobre la visita inventada de Carlos Paz, con fotos de septiembre en una visita de noviembre. `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md`, insight 3.

## Para quién
- **Natalia Ferreyra** (primary): analista de QA senior en una agencia automotriz. Es quien devuelve, espera y relee; recibe el valor.
- **Rubén Olivera** (secondary): shopper freelance que carga desde un Android de gama media, con mala señal y poco espacio. Es quien tiene que cumplir el control; si lo traba, deja de aceptar visitas.
- **Valeria Domínguez** (secondary): coordinadora de campo, la que hoy le escribe al shopper uno por uno por WhatsApp. Sale de la cadena.

Segmento: agencias automotrices sin chequeo de campo antes de QA (`docs/product/opportunities/reportes-incompletos-qa/brief.md`).

## Recorrido del usuario
Recorrido de Natalia en semana pico. Los pasos 1 y 2 vienen de las entrevistas de Luciana y Daniela; desde el paso 3, es el recorrido con la funcionalidad puesta.

1. **Disparador** — Cierra el campo de la ola y el lunes le llegan más de cien reportes de concesionarias para revisar antes de la entrega.
2. Hoy, al abrir cada reporte, encuentra el audio cortado o la foto sin fecha, lo devuelve, le pasa la lista al coordinador y anota el caso en su Excel de devueltos con "cuántas veces fue y vino".
3. Con la funcionalidad, los reportes llegan con el audio de la duración que pide el tipo de visita y con fotos que tienen fecha y hora: el shopper lo resolvió antes de enviar, cuando todavía tenía el archivo.
4. Revisa los completos como siempre: narrativa contra puntaje y que las fotos sean plausibles.
5. Algunos reportes llegan marcados. Si la fecha de una foto no coincide con la de la visita, ve las dos fechas al lado de la foto y decide: aprobar, devolver o anular.
6. Si el shopper declaró que no tiene el original de una pieza, el reporte llega marcado con qué falta y con cuántas veces declaró ese shopper un faltante o una visita corta en las últimas olas. Si declaró que la visita fue más corta, ve la duración declarada al lado de la del audio. Natalia decide en el momento, sin la cadena analista → coordinador → WhatsApp → shopper.
7. **Resultado** — El miércoles no está reabriendo reportes que fueron y vinieron. El Excel de devueltos casi no crece, y el cierre de la ola deja de depender de los últimos reportes que vuelven.

## Historias críticas

### Audio completo antes de enviar
Como Rubén Olivera, quiero que la app me avise antes de enviar si el audio está cortado o es más corto de lo que pide la visita, para corregirlo mientras todavía lo tengo en el celular y que no me rechacen el reporte.

Criterios de aceptación:
- [ ] Si el reporte no tiene audio, o el audio dura menos que el mínimo que la agencia definió para ese tipo de visita, la app no envía y muestra "Todavía no se envió. Está guardado en el celular. Falta: …", con cuánto dura el audio cargado y cuánto pide la visita.
- [ ] Cada tipo de visita arranca con un mínimo de audio sugerido por la plataforma. La agencia lo puede cambiar o quitar. Si lo quita, la app solo controla que haya audio y que se pueda reproducir hasta el final (supuesto #16). Valores sugeridos de partida: test drive 20 min, taller 10 min, salón 10 min y competencia 10 min (ver abajo).

  *Mínimos sugeridos de partida (2026-12-21).* Son bajos a propósito, cerca de la mitad de lo que dura la visita, para no frenar visitas cortas de verdad. Test drive, 20 min: la visita dura unos 40 (Luciana y Daniela, `real`). Taller, 10 min: Daniela aprobó un taller con 15 min de audio (`real`, un caso). Salón y competencia, 10 min: `assumption`, sin datos. Los audios cortados que se contaron se cortaban a los 2 minutos, así que con estos valores ya se frenan. Antes del nivel 1 se ajustan con la duración de los audios de reportes aprobados, por tipo de visita: el mínimo es el percentil 10. Si ese valor y el de partida no coinciden, se usa el más bajo.
- [ ] El control funciona sin señal: el reporte queda guardado en el celular con el control hecho y se envía solo cuando vuelve la conexión.
- [ ] Para reemplazar el audio, la app muestra solo los audios del celular grabados el día de la visita, con su duración, y Rubén elige uno sin entrar a carpetas ni volver a cargar el resto del reporte. *(a confirmar con tech: leer la fecha de los audios de la grabadora, junto con la #15)*
- [ ] Borde: si la visita fue más corta, Rubén elige "la visita duró menos" y carga cuánto duró. Si el audio dura al menos eso, el reporte se envía marcado "visita corta declarada"; si dura menos, sigue frenado. *(a confirmar: margen entre la duración declarada y la del audio)*
- [ ] Borde: si Rubén ya no tiene el audio, puede marcar "no tengo el original" en esa pieza y enviar; el reporte se envía marcado (ver la historia de faltantes declarados).

Se relaciona con: insight 3 de `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md` (Luciana, 31 de 140).

### Fotos obligatorias completas
Como Rubén Olivera, quiero que la app me avise antes de enviar si me falta alguna foto obligatoria, para sacarla o agregarla mientras todavía estoy a tiempo y que no me rechacen el reporte.

Criterios de aceptación:
- [ ] Si faltan fotos obligatorias por cantidad, o un espacio de foto obligatoria está vacío, la app no envía, muestra "Todavía no se envió" y dice cuántas faltan y de qué.
- [ ] Rubén puede agregar la foto que falta desde la cámara o desde la galería sin volver a cargar el resto del reporte.
- [ ] El control funciona sin señal, igual que el del audio.
- [ ] Borde: si Rubén no tiene la foto, puede marcar "no tengo el original" en ese espacio y enviar; el reporte se envía marcado.

Se relaciona con: la categoría "faltan fotos obligatorias" de la clave de T2, y el caso del presupuesto de Luciana, que estaba en el celular de la shopper (`docs/product/evidence/interviews/2027-01-18-luciana-paz.md`).

### Fotos con fecha y hora
Como Rubén Olivera, quiero que la app me diga cuándo una foto no tiene fecha y por qué, para subir el original en lugar de la copia que pasó por WhatsApp.

Criterios de aceptación:
- [ ] Si una foto obligatoria no tiene fecha y hora en sus datos, la app no envía, muestra "Todavía no se envió" y marca cuál es la foto.
- [ ] El mensaje explica en una línea que las fotos reenviadas por WhatsApp pierden la fecha, y ofrece elegir otra foto de la cámara o de la galería.
- [ ] Una foto sacada con la cámara desde la app pasa el control sin pasos extra.
- [ ] Borde: si Rubén no tiene el original, puede marcar "no tengo el original" en esa foto y enviar.

Se relaciona con: insight 3 de `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md` (Daniela, 18 de 120).

### Fecha de la foto distinta de la fecha de la visita
Como Natalia Ferreyra, quiero ver marcada una foto cuya fecha no coincide con la de la visita, con las dos fechas a la vista, para no aprobar una visita con fotos de otro día.

Criterios de aceptación:
- [ ] Al cargar, si la fecha de una foto está fuera del día de la visita, Rubén ve el aviso "Esta foto parece de otro día. Si la sacaste en otro momento, elegí la de la visita". El aviso no muestra la fecha detectada y no bloquea el envío.
- [ ] Si Rubén envía igual, en la revisión la foto aparece marcada con la fecha de la foto y la fecha de la visita, una al lado de la otra.
- [ ] El reporte con una foto marcada se puede filtrar en la cola de revisión.
- [ ] La marca no aprueba, no devuelve ni anula nada por sí sola: la decisión es de Natalia.
- [ ] Borde: si la visita cruza la medianoche, se compara con el horario declarado de la visita y no con el día calendario: las fotos de después de las 0 h dentro de ese horario no se marcan. *(a confirmar con tech: margen fuera del horario)*

Se relaciona con: el caso de Carlos Paz, insight 3 de `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md` (Daniela).

### Faltantes declarados por el shopper
Como Natalia Ferreyra, quiero que un reporte que el shopper envió sin una pieza llegue marcado con qué falta, para decidir en el momento si se aprueba o se anula, sin esperar a nadie.

Criterios de aceptación:
- [ ] El reporte llega a la cola con una marca "faltante declarado por el shopper" y la lista de piezas que faltan (audio, foto y cuál).
- [ ] La marca distingue "no tengo el original" de "visita corta declarada". En la visita corta, Natalia ve la duración declarada al lado de la duración del audio.
- [ ] Al lado de cada faltante declarado, Natalia ve cuántas veces declaró ese shopper "no tengo el original" y cuántas "visita corta" en las últimas 3 olas de la agencia, por separado. El shopper no ve ese conteo.
- [ ] Natalia puede aprobar, devolver o anular el reporte desde la misma pantalla.
- [ ] Borde: un reporte con faltante declarado no se puede aprobar sin que quede registrado quién lo aprobó.

Se relaciona con: Luciana ("Otros ya lo habían borrado, entonces ahí no hay audio y hay que decidir si se anula la visita"), `docs/product/evidence/interviews/2027-01-18-luciana-paz.md`; restricción del brief: el analista conserva la decisión final. El conteo por shopper reemplaza la planilla de "a vigilar" de Natalia (`docs/product/personas/natalia-ferreyra.md`, synthetic) y sale del panel de crítica ([reviews/2026-12-21-1606-critique.md](reviews/2026-12-21-1606-critique.md)).

### Saber qué se pide y en qué estado está el reporte
Como Rubén Olivera, quiero saber antes de la visita qué tengo que traer y, después, si mi reporte se envió, para no quedar mal parado por el celular.

Criterios de aceptación:
- [ ] Al abrir la visita o el cuestionario, Rubén ve qué evidencia es obligatoria y cuánto tiene que durar el audio para esa agencia y ese tipo de visita.
- [ ] El reporte muestra siempre uno de tres estados, en palabras: "Guardado en el celular", "Enviado" o "Falta algo". Mientras no se envió, también dice "Todavía no se envió", todo el tiempo y no solo en el momento del freno.
- [ ] Recién cuando el reporte se envió, la app dice "Ya podés borrar las fotos y el audio de esta visita".
- [ ] Si Rubén envía con un faltante declarado, la app dice "Tu reporte se envió con este faltante. La analista lo revisa; la visita no se anula sola". No dice nada sobre el pago, que decide cada agencia.
- [ ] Borde: si Rubén trabaja para varias agencias, cada visita muestra los requisitos de su propia agencia.

Se relaciona con: las frustraciones de Rubén (no sabe si el reporte se envió o se perdió, se confunde sobre qué es obligatorio, no sabe qué puede borrar), `docs/product/personas/ruben-olivera.md` (synthetic), y el panel de crítica ([reviews/2026-12-21-1606-critique.md](reviews/2026-12-21-1606-critique.md)). No hay entrevistas a shoppers: es la #14, sin verificar.

## Hipótesis
Creemos que, en las agencias automotrices sin chequeo de campo antes de QA, los shoppers van a completar el audio y las fotos que faltan en el momento de enviar cuando la app se los pide, porque en ese momento todavía tienen el archivo original y quieren que no les rechacen el reporte. Así, las devoluciones por datos faltantes que recibe QA van a bajar al menos un 30% de una ola a la siguiente.
Estamos equivocados si, en la primera ola con la funcionalidad, la tasa de devolución por datos faltantes de esas agencias baja menos de un 30% contra la ola anterior, o si los shoppers marcan "no tengo el original" en más de la mitad de los reportes que el control frenó, sin contar las visitas cortas declaradas, o si la tasa de aceptación de visitas de los shoppers en esas agencias baja más de un 40% contra la ola anterior.

*El 30% sale de la #13: si al menos el 60% de lo faltante se detecta al enviar y en más de la mitad de esos casos el shopper tiene el original, se recupera como mínimo un 30% de las devoluciones.*

## Alternativas consideradas
Exploradas en: `docs/product/opportunities/reportes-incompletos-qa/solutions.md`
- A3 `guia-chequeo-campo` — en prueba en paralelo, sin software (T1 y T3). Si las agencias adoptan el chequeo manual, esta funcionalidad le tiene que ganar a algo gratis.
- A2 `chequeo-campo-plataforma` — parked: depende de lo que muestre A3 sobre la capacidad de campo.
- A4 `ciclo-devolucion` — parked: alivia la relectura, no la espera que atrasa el cierre. Vuelve si T2 muestra que lo faltante no se detecta al enviar.

## Probado antes de la spec
Probado en: `docs/product/opportunities/reportes-incompletos-qa/solution-tests.md`
- riskiest belief not tested (declared) · #13. T2 (cuántas devoluciones se podían detectar al enviar) está `ready`, con la condición previa cumplida, pero no corrió: la planilla de clasificación está vacía. La usuaria decidió escribir la spec antes del resultado (2026-12-21).
- T2, ensayo — passed (synthetic, rehearsal) · #13. Con datos inventados dio (a) 67,1% y (b) 52,3%, cerca del umbral. No verifica la #13. Las correcciones que mostró ya están en los materiales de T2.
- T2, segundo ensayo con la clave revisada — passed (synthetic, rehearsal) · #13. (a) 60,8% y (b) 57,7%. Con mínimo de audio, (a) da 66,5%, y sin mínimo, 43,1%. No verifica la #13.
- T4 (usabilidad de la carga), ensayo — passed (synthetic, rehearsal) · #14. Falla 1 sesión de 5, pero con un tiempo máximo por tarea serían 2. Muestra que "volver a grabar" no sirve después de la visita y que el selector de archivos traba a los shoppers con poca experiencia digital. No verifica la #14.
- T1 y T3 prueban A3, no esta funcionalidad. El cruce de los ensayos sintéticos ([analisis-cruzado-ensayos.md](../../opportunities/reportes-incompletos-qa/materials/analisis-cruzado-ensayos.md)) sugiere una hipótesis, sin evidencia: bloquear al enviar rinde en el audio y en la cantidad de fotos, y la guía para shoppers de A3, en las fotos sin fecha que pasaron por WhatsApp.
- Cambios después del panel de crítica (2026-12-21): el aviso de fecha distinta ya no le muestra la fecha al shopper, se agrega "la visita duró menos" y la analista ve el conteo de faltantes declarados por shopper. No invalidan ningún resultado porque T2 no corrió. Para leer T2: una parte de las devoluciones por audio más corto que el mínimo puede ser de visitas cortas de verdad. La clave las cuenta como detectables, y en el producto saldrían como "visita corta declarada".
- Cambios después del ensayo sintético de T4 (2026-12-21): "volver a grabar" se reemplaza por la lista de audios del día de la visita; "Todavía no se envió" se ve mientras el reporte no sale; y el conteo por shopper suma las visitas cortas declaradas. Ningún test real cubría estas partes.
- Cambios después del segundo panel, con quien paga (2026-12-21): los mínimos de audio arrancan sugeridos por la plataforma, la hipótesis suma una guarda sobre la aceptación de visitas y la funcionalidad se incluye en todos los planes. No invalidan ningún resultado. Para leer T2: los datos históricos solo tienen los mínimos que cada agencia configuró. En las agencias sin mínimos, T2 cuenta menos audios cortos como detectables de los que detectaría el producto con mínimos sugeridos.
- Cambio respecto del archivo de soluciones: A1 decía "no deja enviar". Esta spec agrega una salida, "no tengo el original", para que el shopper pueda enviar con el faltante declarado. No invalida ningún resultado porque T2 no corrió, pero T2 debería leerse sabiendo que el bloqueo tiene esa salida.

Métricas: `docs/product/features/validacion-en-carga/metrics.md` (nivel 1; nivel 2 en el anexo)

## Supuestos
Registrados en `docs/product/overview.md`, que es el registro único.
- [feature: validacion-en-carga] [value] #13: al menos el 60% de las devoluciones por datos faltantes se pueden detectar al enviar, y en esos casos el shopper todavía tiene el original. Sin verificar: T2 no corrió.
- [opportunity: reportes-incompletos-qa] [value] #8: perseguir datos faltantes ocupa al menos el 40% del tiempo de QA en semana pico, y esas agencias prefieren que la plataforma lo resuelva antes que montar el chequeo manual.
- [opportunity: reportes-incompletos-qa] [viability] #9: las agencias que se van o bajan de plan mencionan la evidencia faltante o perdida más que otras causas.
- [feature: validacion-en-carga] [usability] #14: Los shoppers con poca experiencia digital y celulares de gama media, como Rubén, completan la carga con los controles sin abandonarla y sin dejar de aceptar visitas de la agencia. Se refuta si, en un test de usabilidad con 5 shoppers del segmento que incluya una carga sin señal, 2 o más no logran enviar o envían con un faltante que tenían en el celular.
- [feature: validacion-en-carga] [feasibility] #15: La app puede leer, sin conexión y en Android de gama media, la duración del audio y la fecha de las fotos, incluidas las que se eligen desde la galería. Se refuta si el test técnico muestra que en una parte relevante de los celulares del segmento la fecha de las fotos de galería no se puede leer o no es confiable.
- [feature: validacion-en-carga] [value] #16: los mínimos de audio sugeridos por la plataforma se ajustan a las visitas reales del segmento: las agencias los mantienen o los ajustan sin quitarlos, y las visitas cortas declaradas no superan el 30% de los reportes. Se refuta si más de la mitad de las agencias quita los mínimos sugeridos en algún tipo de visita que usa, o si las visitas cortas declaradas superan el 30% de los reportes.

## Fuera de alcance
- Juzgar el contenido de la foto (si es la foto correcta o de otro lugar).
- Reemplazar la revisión de QA.
- Bloquear por falta de señal.
- Las visitas que no se cargan o se caen al cierre de campo.
- El historial de devoluciones (desde cuándo y cuántas veces): es A4.
- Qué pasa con el pago del shopper cuando declara un faltante: lo decide cada agencia.
- Venderla como upgrade a Corporativo. Se incluye en todos los planes: el control por metadatos ya es estándar en el mercado (`docs/product/evidence/research/2026-12-20-1412-verificacion-manual-qa.md`), y su valor de negocio es la retención (#9), no el upgrade.

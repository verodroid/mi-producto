---
source: real
opportunity: verificacion-manual-qa
beliefs: "#4 [opportunity: verificacion-manual-qa] [value]"
interview_guide: docs/product/evidence/interview-guides/2026-12-20-1625-verificacion-manual-qa.md
sources:
  - docs/product/evidence/interviews/2027-01-18-luciana-paz.md (real · QA senior · Mirada Sur)
  - docs/product/evidence/interviews/2027-01-19-gonzalo-reartes.md (real · gerente de cuenta · Mirada Sur)
  - docs/product/evidence/interviews/2027-01-20-milagros-quinteros.md (real · QA junior · Cuadrante)
  - docs/product/evidence/interviews/2027-01-21-esteban-lucero.md (real · QA · Pulso Retail)
  - docs/product/evidence/interviews/2027-01-22-florencia-aguero.md (real · coordinadora de calidad · Pulso Retail)
  - docs/product/evidence/interviews/2027-01-25-ramiro-ceballos.md (real · gerente de cuenta · Cuadrante)
  - docs/product/evidence/interviews/2027-01-26-daniela-moyano.md (real · QA · Vértice)
  - docs/product/evidence/interviews/2027-01-27-hugo-ferrero.md (real · QA · Vértice)
  - docs/product/evidence/interviews/2027-01-28-agustina-ledesma.md (real · QA junior · Norte Grande)
  - docs/product/evidence/interviews/2027-02-01-sebastian-oviedo.md (real · líder de QA · Prisma)
  - docs/product/evidence/interviews/2027-02-03-carla-gimenez.md (real · gerenta de cuenta · Prisma)
  - docs/product/evidence/interviews/2027-02-05-ignacio-barreiro.md (real · QA senior · Faro, Uruguay)
n: 12 entrevistas (8 de QA, 4 gerentes de cuenta) en 7 agencias (6 de Argentina, 1 de Uruguay)
---
# Insights de entrevistas: qué frena y qué rompe la revisión de QA automotriz

created: 2026-12-20 18:06

## Corpus y límites

- **Quiénes:** 12 entrevistas reales de exploración. Hay 8 personas de QA (2 novatas de 5 y 8 meses, 6 con 2 a 11 años) y 4 gerentes de cuenta. Son 7 agencias, y en 5 de ellas se entrevistó a dos personas.
- **Las agencias se dividen en dos grupos.** Unas tienen un **chequeo de campo antes de QA**: Pulso Retail y Faro. Las otras no: Mirada Sur, Vértice y Cuadrante. Las marcas también se dividen: unas **cambian sus condiciones todos los meses** (la francesa, la estadounidense, la coreana de Pulso) y otras **casi no las cambian** (la italiana, los importadores de Uruguay). Muchas diferencias entre entrevistas se explican por estos dos ejes.
- **Sesgo del entrevistador:** hubo tres preguntas inductivas. A Milagros se le preguntó "o sea que sentirías que lo que más te frena es cruzar…" y ella respondió que sí; por eso esa respuesta pesa menos. Ramiro y Carla también recibieron preguntas inductivas, pero las rechazaron, y eso refuerza sus respuestas.
- **Fechas:** los archivos tienen fechas de enero y febrero de 2027, posteriores a este análisis. Se dejaron como están.
- Según la regla de la guía, lo que cada persona "cambiaría" se registra aparte y no cuenta como evidencia. Acá solo se usa como contexto.

## Los errores que encontró la marca (objetivo 3)

Se reunieron los reclamos concretos que contaron los participantes. Cuando dos personas de la misma agencia contaron el mismo caso, se contó una sola vez.

| Tipo | Reclamos | Casos |
|---|---|---|
| Condiciones o reglas de la marca vigentes a la fecha de la visita | 5 | Alta Gracia (Mirada Sur), foto de la orden de reparación (Cuadrante), accesorios de regalo (Pulso), bonificación del 8% (Prisma), tasa de Bell Ville (Prisma) |
| Armado del informe (copiar del Excel al Word o PPT) | 4 | Río Cuarto 7→9 (Mirada Sur), nombre de un vendedor (Cuadrante), promedio de la zona sur (Pulso), Santa Fe cruzado (Prisma) |
| Narrativa contra puntaje | 3 | saludo (Vértice), Las Piedras y tarjeta (Faro) |
| Contenido falso o fecha incorrecta | 2 | visita inventada en Carlos Paz (Vértice), visita en horario imposible (Pulso) |
| Pregunta subjetiva del cuestionario | 1 | "clima de confianza" en Jesús María (Vértice) |

Además, 2 analistas de QA (las dos novatas, Milagros y Agustina) **no conocen ningún reclamo**, y 1 (Esteban) se entera solo a través de su coordinadora.

---

## 1. QA no sabe qué condiciones de la marca regían el día de la visita, y esa es la causa más frecuente de los errores que encuentra la marca

Esto pasa en las marcas que cambian sus condiciones todos los meses (promociones, tasas, bonos, requisitos de fotos). El cambio llega por mail al gerente de cuenta, que lo reenvía a QA cuando se acuerda, por WhatsApp o con una captura. No hay un lugar donde la regla quede asociada a una fecha. Eso causa 5 de los 15 reclamos (es el tipo más común) y frena la revisión en pico. A Florencia le costó un día suyo, una tarde de dos analistas y un día de atraso en la entrega. Agustina tuvo 4 reportes parados un día entero, y Florencia y Sebastián tuvieron reportes en pausa 3 y 5 días esperando que la marca respondiera. Para el producto, esto significa que la verificación necesita poder responder "¿qué regía para esta marca en esta fecha?". Ese registro de condiciones por fecha, asociado a cada visita, hoy no existe, y lo que lo vuelve difícil es la fecha, no la lectura. Además, la regla tiene que poder cargarse sin pasar por el gerente de cuenta.

- **Recurrencia:** 7 de 12 lo mencionaron **de forma espontánea** como causa de una demora o de un error, según la regla de la guía: Gonzalo, Milagros, Florencia, Ramiro, Agustina, Sebastián y Carla. Son 5 de las 7 agencias. No lo mencionaron quienes trabajan con marcas que casi no cambian (Daniela, Hugo, Ignacio, Esteban) ni Luciana.
- **Hay un riesgo:** a veces la marca tampoco sabe qué regía. Florencia: "me ha pasado de preguntar y que me contesten dos personas de la marca cosas distintas". Sebastián: "si la marca misma sabe lo que quiere. A veces no".

> Evidencia: "Que cada visita supiera qué reglas regían el día que se hizo. Hoy eso vive en mi cabeza y en mi Word." — Florencia (Pulso Retail)
> "No es que sea difícil, es que está en mi teléfono y no en la cabeza del que revisa." — Carla (Prisma)
> "Te diría que es lo que más miedo me da, más que el tiempo." — Sebastián (Prisma), sobre la parte comercial

## 2. Para la marca, un error del informe es un error de la agencia: copiar al Word o al PPT cuesta casi tantos reclamos como QA, y uno o dos días por ola

Los 4 gerentes de cuenta copian a mano los números del Excel exportado a una plantilla de Word o de PowerPoint, concesionario por concesionario. Eso les lleva entre un día y medio y dos días por ola, y lo hacen siempre al final, cuando todo está aprobado. Así salieron 4 de los 15 reclamos: un 7 que pasó a 9, dos concesionarios cruzados, un promedio que dejó afuera a uno y el nombre de un vendedor copiado de la narrativa. Cada uno costó "una semana de explicaciones". La marca no distingue entre QA y el informe ("para la marca es Prisma"). Si el producto mejora solo la revisión, deja afuera un tercio de lo que hace quedar mal a la agencia. Además, el informe es el último paso antes de la entrega, así que recibe todo el atraso acumulado en los pasos anteriores.

- **Recurrencia:** los 4 gerentes de cuenta (Gonzalo, Ramiro, Carla y, de forma indirecta, el dueño de Faro según Ignacio), más Florencia y Sebastián, que contaron el error del informe de su propio gerente. Son 4 agencias con un reclamo por el informe.

> Evidencia: "No tener que copiar al Word. Que el informe salga solo con los números, y yo escribo la parte que piensa. Porque lo que me cobra la marca es la parte que piensa." — Gonzalo (Mirada Sur)
> "Paso un día copiando números. Si eso se arreglara, tendría tiempo para leer las circulares con QA." — Carla (Prisma)

## 3. Donde no hay chequeo de campo antes de QA, la mitad de la semana pico se va en devolver reportes incompletos; donde lo hay, ese problema desapareció

En Mirada Sur y en Vértice no hay ese chequeo, y las analistas cuentan que "la mitad de la semana" se fue en idas y vueltas. A Luciana le faltaba el audio en 31 de 140 reportes. A Daniela le llegaron 18 de 120 fotos sin fecha porque WhatsApp les borra los metadatos, y un shopper reenvió la misma foto 3 veces. Las dos llevan un Excel de devueltos con una columna de "cuántas veces fue y vino", porque la plataforma solo dice "devuelto". Pulso y Faro resolvieron lo mismo con un control previo en campo ("le agregamos dos horas a campo y le sacamos días a QA"). Para el producto, una validación en la app del shopper (audio completo, foto con metadatos y con fecha que coincida con la de la visita) y un seguimiento de devoluciones (desde cuándo y cuántas veces) atacan una demora grande con una solución barata y ya probada por las agencias. Ese mismo control de la fecha habría detectado el único fraude grave del corpus: las fotos de septiembre en Carlos Paz.

- **Recurrencia:** 4 de 12 (Luciana, Daniela, Esteban y Florencia, estos dos por haberlo resuelto) más Ignacio, que tiene un control previo informal. Un problema vecino: las **visitas que no se cargan o que se caen** al cierre de campo. A Ramiro le costaron 4 días y a Sebastián 2 días en cada pico, en los que hizo de coordinador de campo.

> Evidencia: "La plataforma me dice que está devuelto, pero no me dice hace cuánto ni cuántas veces." — Luciana (Mirada Sur)
> "Miré que tuviera fecha, no cuál." — Daniela (Vértice), sobre la visita inventada que la marca descubrió con las cámaras

## 4. Cruzar la narrativa con el puntaje solo es lento para las novatas y en las visitas de competencia; las senior lo resuelven en 2 o 3 minutos con una lista de preguntas clave

Las personas con experiencia van directo a las 5 a 8 preguntas que suelen generar diferencias y tardan 2 o 3 minutos. Esteban, Sebastián (que tiene una "ficha" por marca), Hugo y Florencia ("es lo más fácil del trabajo") no lo ven como un problema. Sí cuesta en tres casos. Las novatas (Milagros y Agustina) suben y bajan entre el cuestionario de 80 preguntas y la narrativa. En las visitas de competencia y en las narrativas de tres líneas, Ignacio pasa el 80% de su semana leyendo. Las dos novatas y Ignacio arman un Excel con la narrativa al lado de las preguntas críticas. Ese Excel se usa para **revisar**, no para el informe. Este tipo de error causó 3 de los 15 reclamos. Para el producto, una vista de la narrativa al lado de las preguntas críticas de cada marca resuelve casi todo. Un cruce automático con IA como argumento central de venta choca con el escepticismo de los líderes.

- **Recurrencia:** 3 de 8 personas de QA tienen el problema (Milagros, Agustina, Ignacio). 4 de 8 dicen explícitamente que es rápido. Sebastián dice que Camila, una novata de su equipo, diría lo contrario.

> Evidencia: "Escucho mucho que se va a resolver con IA, que la IA va a leer la narrativa y comparar con el puntaje. Bueno, puede ser. Pero eso ya lo hacemos rápido. La IA no me va a reprogramar una visita en Paraná." — Sebastián (Prisma)
> "Ver la narrativa al lado de los puntajes en la misma pantalla, sin bajar a Excel. Es lo único." — Ignacio (Faro)

## 5. Las analistas novatas aprueban con dudas y nunca se enteran si se equivocaron: el criterio depende de la senior y los reclamos no vuelven a QA

Las novatas dependen de una senior que funciona como "el manual" y que está igual de saturada. Agustina mandó una consulta a las 11 y recibió la respuesta a las 21. Al final del día, aprueban con lo que puso el shopper (Agustina lo hizo con 2 reportes, Milagros "sin leer toda la narrativa"). Ninguna de las dos supo nunca de un reclamo de la marca, aunque las evalúan por los rechazos. Cada analista tiene su propia lista de promociones (Milagros en el celular, Agustina en un Excel de 15 filas) y no la comparte. El criterio vive en una sola persona, y si esa persona falta en pico, el equipo se queda sin él ("si yo me enfermo en una semana pico, no sé qué pasa"). Para el producto, que cada reclamo de la marca quede asociado a la visita y a quien la aprobó cierra el ciclo de aprendizaje. Que las reglas vigentes sean del equipo y no de una persona (ver insight 1) reduce la dependencia de las senior.

- **Recurrencia:** las dos novatas (Milagros y Agustina) y tres personas senior que funcionan como fuente del criterio (Florencia, Hugo y las Sole y Gabriela que nombran las novatas).

> Evidencia: "No sé. Supongo que si estuviera mal, Gabriela me diría. Pero Gabriela no tiene tiempo para eso." — Agustina (Norte Grande)
> "Quizás cómo aprendemos los nuevos. Porque es todo de boca en boca." — Milagros (Cuadrante)

---

## Señales débiles (una sola voz, para seguir)

- **Preguntas subjetivas del cuestionario.** Una pregunta como "¿generó un clima de confianza?" del 1 al 5 da puntajes opuestos para el mismo vendedor y provocó un reclamo (Hugo, Vértice). Ignacio cuenta algo parecido: le cuesta saber "lo que quiso decir el shopper".
- **Visitas de competencia que se revisan menos.** Una tasa mal anotada terminó en una presentación de la marca (Sebastián). Ignacio también nombra la competencia como lo más difícil.
- **Audios que se escuchan salteados en pico.** Lo dicen 4 personas (Daniela, Hugo, Ignacio, Luciana). Es un punto ciego reconocido, pero solo causó un error conocido (Carlos Paz).
- **Prioridades que cambian a mitad de la semana** por WhatsApp (Esteban).

## Recordatorio

Estas son 12 entrevistas de exploración. Muestran patrones y su recurrencia, pero los conteos (como 5 de 15) no son proporciones del mercado. Las dos divisiones de "Corpus y límites" (chequeo de campo sí o no, marca que cambia o no) explican gran parte de las diferencias. Conviene usarlas para segmentar antes de generalizar.

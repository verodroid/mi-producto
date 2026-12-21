---
created: 2026-12-20 18:44
status: framed
segment: analistas de QA de agencias automotrices donde campo no controla que el reporte esté completo antes de que pase a QA
personas: natalia-ferreyra, valeria-dominguez, ruben-olivera, joaquin-medina, carolina-bustos, francisca-alvarez
---

# Oportunidad: Reportes incompletos que vuelven a QA una y otra vez

En las agencias donde nadie controla que el reporte esté completo antes de que llegue a QA, los analistas pierden hasta la mitad de la semana pico en devoluciones y esperas. Les llegan audios cortados, fotos sin fecha o evidencia faltante, devuelven el reporte, esperan al shopper y, cuando vuelve, lo leen entero otra vez. La plataforma muestra que el reporte está "devuelto", pero no desde cuándo ni cuántas veces, así que llevan el seguimiento en un Excel propio. Es urgente ahora porque la encuesta y las entrevistas coinciden en que esta espera es el principal cuello de botella del pico para los analistas con experiencia, y porque el cierre de cada ola depende de que vuelvan los últimos reportes.

## Segmento y personas

- Natalia Ferreyra (primary): lo sufre. Es analista senior, y en la encuesta 7 de 9 analistas con más de 3 años ponen la espera por datos faltantes en primer lugar.
- Valeria Domínguez (secondary): lo sufre. Es coordinadora de campo, la que le escribe al shopper uno por uno.
- Rubén Olivera (secondary): no lo sufre, pero lo origina. Cualquier control en la app de carga lo afecta, y trabaja para tres agencias.
- Joaquín Medina (primary): lo sufre menos. A los novatos los frena más el cruce y las condiciones (5 de 5 en la encuesta).
- Carolina Bustos (secondary): no lo sufre de forma directa, pero sufre las consecuencias. No puede empezar el informe hasta que vuelve el último reporte.
- Francisca Álvarez (tertiary): no lo sufre. Paga y decide, así que sirve para la creencia de viabilidad, aunque su agencia es de retail y banca.
- Martín Sosa (negative): fuera de alcance.
- Faltan:
  - Dueño o gerente de operaciones de una agencia automotriz sin chequeo de campo: decide si adopta una solución o copia el proceso manual.

## Señales

| Señal | Provenance | Fuente |
|---|---|---|
| La espera por datos faltantes es la tarea n.º 1 en semana pico para el 54% de los analistas (14 de 26), y el principal motivo del reporte que más tardó (11 de 26) | survey | `docs/product/evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md` (n = 26) |
| 14 de 23 analistas que exportan a planilla la usan para seguir devueltos y pendientes | survey | misma (n = 23) |
| "La mitad de la semana" pico se fue en idas y vueltas: 31 de 140 reportes sin audio completo, y 18 de 120 fotos sin fecha porque WhatsApp borra los metadatos | real | `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md` (Luciana, Daniela) |
| En las dos agencias con chequeo de campo antes de QA el problema desapareció: "le agregamos dos horas a campo y le sacamos días a QA" | real | misma (Florencia, Esteban, Ignacio) |
| Controlar la fecha de la foto habría detectado el único fraude grave del corpus (fotos de septiembre en una visita de noviembre) | real | misma (Daniela) |
| Un problema vecino: las visitas que no se cargan o se caen al cierre de campo cuestan 4 días (Ramiro) y 2 días (Sebastián) por pico | real | misma; señal débil, 2 voces y una respuesta abierta de la encuesta |

## Resultado de negocio

- **Métrica principal: retención en la renovación** de las agencias automotrices. Va directo sobre la creencia #1 del overview: las agencias se van por la inestabilidad del flujo de carga (fotos o audios perdidos).
- **Métrica de guarda: tasa de aceptación de visitas de los shoppers** en las agencias del segmento, para ver si los controles en la carga espantan a los shoppers, que trabajan para varias agencias. Reemplaza a la tasa de upgrade de Avanzado a Corporativo el 2026-12-21: la solución se incluye en todos los planes ([spec](../../features/validacion-en-carga/spec.md)).

## Restricciones

- Cualquier control en la app de carga lo sufre el shopper, que es freelance y trabaja para varias agencias. No puede volver la carga tan engorrosa que los shoppers dejen de aceptar visitas.
- Compatibilidad con el flujo actual de la plataforma y con los cuestionarios de cada marca, porque cada marca pide evidencias distintas.
- Privacidad de los empleados evaluados (los audios y las fotos los incluyen).
- El analista conserva la decisión final sobre cada reporte.

## Creencias

Están registradas en `docs/product/overview.md`, que es el registro único.

- [opportunity: reportes-incompletos-qa] [value] En las agencias automotrices sin chequeo de campo antes de QA, perseguir datos faltantes ocupa al menos el 40% del tiempo de QA en semana pico, y esas agencias prefieren que la plataforma lo resuelva antes que montar el chequeo manual. Se refuta si esas agencias lo ubican por debajo de un cuarto de su tiempo, o si al conocer el chequeo manual lo adoptan y el problema desaparece.
- [opportunity: reportes-incompletos-qa] [viability] Las agencias que se van o bajan de plan mencionan la evidencia faltante o perdida más que otras causas, así que resolverla protege la retención. Se refuta si en los datos de bajas y downgrades predominan otras causas.
- Relacionadas a nivel producto: la #1 (las agencias se van por inestabilidad del flujo de carga) y la #3 (se quedan porque se facilita la carga y la validación). Esta oportunidad es su versión concreta para el segmento automotriz.

## Agenda de investigación

| Creencia | Instrumento | Decisión que destraba | Para cuándo |
|---|---|---|---|
| value | Datos propios: tasa de devolución por agencia, cuántas veces vuelve el mismo reporte, tiempo entre devolución y reenvío, y qué falta (audio, foto, metadatos) | Si el problema es grande fuera de las agencias entrevistadas, y qué evidencia falta más seguido | 2027-02-26 |
| viability | Datos propios: cruzar la tasa de devolución con bajas y downgrades de los últimos 24 meses | Si resolverlo mueve la retención o solo ahorra tiempo | 2027-02-26 |
| value | Entrevistas a 3 o 4 dueños o coordinadores de agencias sin chequeo de campo: por qué no lo tienen, y si lo copiarían | Si la alternativa a vencer es la plataforma o un proceso manual gratis | 2027-03-12 |
| value | Entrevistas a 4 o 5 shoppers (sugerido por Daniela): por qué faltan los datos y qué tolerarían en la app | Si los controles en la carga son viables del lado del shopper | 2027-03-12 |

## Ideas candidatas (no evaluadas)

- Que la app de carga no deje enviar sin audio completo o sin fotos con metadatos (pedido de Luciana y Daniela). → `chosen` como A1 `validacion-en-carga` en [solutions](solutions.md)
- Aviso cuando la fecha de la foto no coincide con la de la visita (pedido de Daniela). → `chosen`, unida a A1 `validacion-en-carga` en [solutions](solutions.md)
- Historial de devoluciones en la plataforma: desde cuándo está devuelto y cuántas veces volvió. → `parked`, dentro de A4 `ciclo-devolucion` en [solutions](solutions.md)
- Paso de chequeo de completitud para campo dentro de la plataforma, que reproduzca el proceso de Pulso. → `parked` como A2 `chequeo-campo-plataforma` en [solutions](solutions.md)
- Explicarle al shopper por qué se devuelve cada cosa (sugerido por Daniela). → `chosen`, dentro de A3 `guia-chequeo-campo` en [solutions](solutions.md)

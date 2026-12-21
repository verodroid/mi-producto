---
created: 2026-12-20 19:05
opportunity: reportes-incompletos-qa
status: testing-several
chosen: guia-chequeo-campo, validacion-en-carga
tests: docs/product/opportunities/reportes-incompletos-qa/solution-tests.md
---

# Soluciones para: Reportes incompletos que vuelven a QA una y otra vez

## Qué dice la evidencia ahora

- El problema está bien respaldado. En la encuesta, el 54% de los analistas pone primero la espera por datos faltantes (`survey`, n=26, `docs/product/evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md`). En las entrevistas, dos analistas de agencias sin chequeo de campo dicen que se les fue "la mitad de la semana" en idas y vueltas (`real`, `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md`).
- Las creencias #8 (las agencias prefieren la plataforma antes que el chequeo manual) y #9 (la evidencia faltante explica las bajas) siguen sin verificar.
- El control por metadatos y GPS ya es estándar en el mercado (Checker): no diferencia a Incógnita (`secondary`, `docs/product/evidence/research/2026-12-20-1412-verificacion-manual-qa.md`).
- Persona sintética Rubén: carga con mala señal y poco espacio en el celular (`synthetic`, `docs/product/personas/ruben-olivera.md`). Cualquier control en la app tiene que tenerlo en cuenta.

## Línea de base: lo que se hace hoy

1. **Agencias sin chequeo de campo** (Mirada Sur, Vértice): la analista devuelve el reporte, le avisa al coordinador y el coordinador le escribe al shopper por WhatsApp, uno por uno. La analista lleva un Excel de devueltos con una columna de "cuántas veces fue y vino" y relee el reporte entero cuando vuelve (`real`, Luciana y Daniela; `survey`, 14 de 23 usan la planilla para eso).
2. **Agencias con chequeo de campo** (Pulso, Faro): campo revisa que el reporte esté completo antes de QA. "Le agregamos dos horas a campo y le sacamos días a QA" (`real`, Florencia). Es gratis y funciona: es el rival más fuerte de cualquier software.

## Alternativas

### A1. Validar en la carga (`validacion-en-carga`)
La app del shopper no deja enviar el reporte si el audio no dura lo esperado para el tipo de visita, o si las fotos no tienen metadatos. Avisa cuando la fecha de la foto no coincide con la de la visita. Ataca el origen del problema. Es para Natalia Ferreyra (primary) y Valeria Domínguez (secondary), y lo tiene que cumplir Rubén Olivera (secondary). Reemplaza la devolución y el ida y vuelta por WhatsApp.

### A2. Chequeo de campo dentro de la plataforma (`chequeo-campo-plataforma`)
Un paso y una cola para que el coordinador de campo confirme que el reporte está completo antes de que pase a QA: el proceso de Pulso hecho producto. Lo haría Valeria Domínguez (secondary) y lo recibiría Natalia Ferreyra (primary). Reemplaza el Excel de devueltos de QA.

### A3. Guía del chequeo de campo, sin software (`guia-chequeo-campo`)
Customer Success le entrega a cada agencia la lista de chequeo de Pulso. Además hay una guía corta para shoppers: por qué se devuelve cada cosa y que no hay que pasar las fotos por WhatsApp. Es lo más chico que podría funcionar. Es para los dueños o coordinadores de las agencias, y para los shoppers. Reemplaza el "no sabíamos que se podía hacer así".

### A4. Ciclo de devolución en la plataforma (`ciclo-devolucion`)
QA marca exactamente qué falta, el shopper recibe el pedido directo y sube solo esa pieza, y QA revisa solo lo nuevo. La plataforma muestra desde cuándo está devuelto el reporte y cuántas veces volvió. Es para Natalia Ferreyra (primary) y Valeria Domínguez (secondary). Reemplaza el Excel de devueltos y la cadena coordinador → WhatsApp → shopper.

## Comparación

| Alternativa | Deseable | Factible | Viable | Creencia más riesgosa |
|---|---|---|---|---|
| A1 | `mixed`: pain evidenced, relief not tested. Los dos casos contados (31 de 140 audios cortados, 18 de 120 fotos sin metadatos) se detectan automáticamente, y habría detectado el fraude de Carlos Paz (`real`, insights 1806) | `to check with tech`: app sin señal, metadatos de fotos de la galería, duración esperada por tipo de visita; Rubén (`synthetic`) | `mixed`: va sobre la #1 (retención), pero la #9 está sin verificar. Es paridad con el mercado (`secondary`, research 1412) | La mayoría de lo que falta se puede detectar al enviar, y el shopper todavía tiene el original |
| A2 | `mixed`: el mecanismo alivia en las 2 agencias que lo hacen a mano (`real`). No está probado que la versión en la plataforma les gane a las dos horas manuales | `to check with tech` | `mixed` (`assumption`) | Las agencias sin chequeo no lo tienen porque les falta una herramienta, no porque campo no tenga tiempo |
| A3 | `mixed`: el proceso funciona en 2 agencias (`real`); no se sabe si una agencia lo adopta solo con una guía | `strong`: no hay nada que construir; solo tiempo de Customer Success (`assumption`) | `mixed` (`assumption`): protege la retención casi sin costo, sin valor de plan | Las agencias sin chequeo lo adoptan cuando reciben la guía, y bajan sus devoluciones |
| A4 | `mixed`: pain evidenced, relief not tested. 14 de 23 siguen las devoluciones en Excel (`survey`). Lo que cuesta es reabrir y releer, no esperar (`real`, Luciana) | `to check with tech` | `mixed` (`assumption`): no acorta el cierre de la ola | El costo para QA está en releer y seguir, no en esperar al shopper |

Ninguna alternativa tiene `strong` en deseable: toda la evidencia es sobre el problema, ninguna sobre la solución.

## Decisión

Se eligen **A3 y A1 para testear en paralelo** (`testing-several`). Fue la recomendación de la IA y la usuaria la aceptó el 2026-12-20.

- **A3** es la prueba más barata y responde la creencia #8. Si las agencias adoptan el chequeo manual, cualquier software tiene que ganarle a algo gratis. Si no lo adoptan, el motivo (falta de tiempo o de herramienta) decide entre A2 y lo demás.
- **A1** ataca el origen y cubre los dos casos que contaron las analistas, con un beneficio extra contra el fraude.

Qué cambiaría esta decisión:
- Si los datos de devoluciones muestran que lo que falta es sobre todo contenido que no se puede detectar automáticamente, A1 cae y sube A4.
- Si A3 funciona, la oportunidad pasa a ser de proceso, y A2 pasa a ser el software que la sostiene.

## Para testear

- **A3:** "Al menos la mitad de las agencias automotrices sin chequeo de campo que reciben la guía la adoptan en su próxima ola, y su tasa de devolución por datos faltantes baja al menos un 30%." Es la que la mata: si las agencias no adoptan un proceso gratis y probado, la guía no sirve, y el motivo dice qué tendría que resolver el software. Diseñado como T1 (adopción) y T3 (baja de devoluciones) en [solution-tests](solution-tests.md).
- **A1:** "Al menos el 60% de las devoluciones por datos faltantes son de algo que se puede detectar al enviar el reporte (audio más corto de lo esperado, fotos sin metadatos o con otra fecha), y en esos casos el shopper todavía tiene el archivo original." Es la que la mata: si lo que falta no se puede detectar o ya se perdió, bloquear el envío no recupera nada y solo traba al shopper. Diseñado como T2 en [solution-tests](solution-tests.md).

## Propuesta de valor: guía del chequeo de campo (A3)

- **Alivia:** la mitad de la semana pico que Natalia pierde devolviendo reportes incompletos y esperando al shopper (`real`, Luciana y Daniela; `survey`, 54%).
- **Crea:** reportes que llegan completos a QA, a cambio de unas dos horas de campo por ola, como en Pulso.
- **Reemplaza:** el Excel de devueltos y la cadena por WhatsApp. Cambiarían porque el ida y vuelta cuesta días de QA y el chequeo cuesta horas de campo.
- **Deliberadamente no hace:** no cambia la app ni la plataforma, y no resuelve las visitas que se caen o no se cargan al cierre.

## Propuesta de valor: validar en la carga (A1)

- **Alivia:** las devoluciones por audio cortado y fotos sin metadatos, los dos casos más contados (`real`), y el fraude con fotos viejas (`real`, Daniela).
- **Crea:** el problema se resuelve en el momento en que el shopper todavía tiene el archivo, no días después, y la analista ya no persigue nada.
- **Reemplaza:** la devolución, el aviso al coordinador y el WhatsApp al shopper. Cambiarían porque el problema se corta antes de llegar a QA, sin sumar trabajo a campo.
- **Deliberadamente no hace:** no juzga el contenido de la foto (si es la foto correcta), no reemplaza la revisión de QA y no bloquea por falta de señal: guarda y envía cuando hay conexión.

## Creencias

- [opportunity: reportes-incompletos-qa] [value] #8 del overview, como está registrada.
- [opportunity: reportes-incompletos-qa] [viability] #9 del overview, como está registrada.
- [feature: guia-chequeo-campo] [value] #12 del overview: al menos la mitad de las agencias automotrices sin chequeo de campo que reciben la guía la adoptan en su próxima ola, y su tasa de devolución por datos faltantes baja al menos un 30%. Se refuta si la adopta menos de la mitad, o si la tasa no baja en las que la adoptan.
- [feature: validacion-en-carga] [value] #13 del overview: al menos el 60% de las devoluciones por datos faltantes son de algo que se puede detectar al enviar el reporte, y en esos casos el shopper todavía tiene el archivo original. Se refuta si en los datos de devoluciones lo detectable queda por debajo del 60%, o si en la mayoría de esos casos el shopper ya no tiene el archivo.

## Descartadas o en espera

- **A2 (`parked`):** depende de lo que muestre A3 sobre la capacidad de campo. Vuelve si las agencias no adoptan la guía por falta de herramienta y no por falta de tiempo.
- **A4 (`parked`):** alivia la relectura, pero no la espera calendario que atrasa el cierre de la ola. Vuelve si A1 cae porque lo que falta no se puede detectar automáticamente.

## Resultado

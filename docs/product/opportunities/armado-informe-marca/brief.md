---
created: 2026-12-20 18:44
status: framed
segment: gerentes de cuenta de agencias automotrices que entregan un informe por ola a la marca
personas: carolina-bustos, hernan-iturbe, francisca-alvarez, natalia-ferreyra
---

# Oportunidad: Informe de cada ola armado a mano

Los gerentes de cuenta de las agencias automotrices pasan un día y medio a dos días por ola copiando números del Excel exportado a un Word o PowerPoint, concesionario por concesionario, en el formato que pide cada marca. Es el último paso antes de la entrega, así que recibe todo el atraso acumulado. Cuando un número se copia mal, el error llega a la marca, y la marca no distingue un error del informe de uno de QA. Es urgente ahora porque dos marcas pidieron por escrito bajar el plazo de entrega de 9 a 5 días hábiles, y el armado manual es el paso que más tiempo fijo agrega al final.

## Segmento y personas

- Carolina Bustos (secondary): lo sufre. Arma el informe y negocia el plazo con la marca.
- Hernán Iturbe (tertiary): no lo sufre, pero sufre las consecuencias. Recibe los errores y es quien pidió bajar el plazo. Sirve para la creencia de viabilidad del lado de la marca.
- Francisca Álvarez (tertiary): no lo sufre. Decide el upgrade. Es referencia provisoria, porque su agencia está fuera del vertical automotriz.
- Natalia Ferreyra (primary): no lo sufre. Le pasa al gerente un resumen de incidencias, nada más.
- Faltan:
  - Dueño de una agencia automotriz chica que arma el informe él mismo (como en Faro): sufre el problema y decide la compra a la vez.

## Señales

| Señal | Provenance | Fuente |
|---|---|---|
| 4 de los 15 reclamos de la marca contados en las entrevistas nacieron en el armado del informe (un 7 que pasó a 9, dos concesionarios cruzados, un promedio que dejó afuera a uno, el nombre de un vendedor) | real | `docs/product/evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md` |
| Los 4 gerentes de cuenta entrevistados tardan un día y medio a dos días por ola en armarlo a mano | real | misma (Gonzalo, Carla, Ramiro; el dueño de Faro, según Ignacio) |
| "Para la marca es Prisma": la marca no distingue un error del informe de uno de QA | real | misma (Sebastián) |
| Los 8 gerentes de cuenta encuestados usan la exportación para el informe, y 3 de sus 6 últimos reclamos fueron "dato mal copiado" | survey | `docs/product/evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md` (n = 8) |
| "Informe completo" fuera de la plataforma: 7 menciones en las respuestas abiertas, sobre todo de gerentes de cuenta | survey | misma |
| Dos marcas pidieron por escrito bajar el plazo del informe de 9 a 5 días hábiles | real | `docs/product/opportunities/verificacion-manual-qa/brief.md` (pedidos escritos de clientes) |
| "El resumen para el cliente lo armo a mano en un Word" en los comentarios negativos del segmento | survey | `docs/product/opportunities/verificacion-manual-qa/brief.md` (encuesta trimestral; n no informado) |

## Resultado de negocio

- **Métrica principal: retención en la renovación** de las agencias automotrices. Un informe tarde o con errores pone en riesgo la cuenta de la agencia con la marca, y con ella la licencia en Incógnita.
- **Métrica secundaria: tasa de upgrade de Avanzado a Corporativo**, si la solución se empaqueta como valor de plan. Es la única oportunidad donde quien sufre el problema (el gerente de cuenta) trabaja al lado de quien decide la compra (el dueño).

## Restricciones

- Cada marca pide su propio formato (Word, PowerPoint para presentar a la red), así que cualquier solución tiene que convivir con plantillas distintas.
- El gerente de cuenta escribe el análisis: "lo que me cobra la marca es la parte que piensa". La solución no reemplaza esa parte.
- Reglas éticas y de la marca: no nombrar ni identificar a vendedores en el informe.
- Privacidad de los datos de cada marca.
- Compatibilidad con los scorecards y el tablero que ya ve el cliente final.

## Creencias

Están registradas en `docs/product/overview.md`, que es el registro único.

- [opportunity: armado-informe-marca] [value] Los gerentes de cuenta de las agencias automotrices pasan al menos un día por ola copiando números del Excel al informe, y los errores de copia son al menos el 25% de los reclamos de la marca. Se refuta si la mayor parte del tiempo del armado es análisis y no copia, o si en los registros de reclamos esos errores son raros.
- [opportunity: armado-informe-marca] [viability] Acortar el armado del informe es lo que permite cumplir el plazo de 5 días hábiles que piden las marcas, y cumplirlo protege la cuenta de la agencia. Se refuta si el atraso viene sobre todo de campo o de QA, o si las marcas que pidieron el plazo no lo sostienen como condición.
- Relacionadas a nivel producto: la #3 (las agencias se quedan por lo que la plataforma les facilita, no por el tablero del cliente). Esta oportunidad la pone a prueba: si el informe pesa, el tablero y la salida hacia la marca importan más de lo que la creencia supone.

## Agenda de investigación

| Creencia | Instrumento | Decisión que destraba | Para cuándo |
|---|---|---|---|
| viability | Datos propios: cuántas cuentas automotrices exportan al cierre de cada ola, y cuánto pasa entre el último reporte aprobado y la entrega | Si el informe es el tramo largo del plazo o lo es campo | 2027-02-26 |
| value | Entrevistas a 3 o 4 gerentes de cuenta fuera de Córdoba y a un dueño que arme el informe él mismo: cuánto es copia y cuánto análisis, y qué formatos piden sus marcas | Si el problema se repite fuera de Córdoba y cuánto varían los formatos | 2027-03-12 |
| viability | Conversación con 2 responsables de calidad de red de las marcas que pidieron el plazo de 5 días | Si el plazo es una condición para renovar con la agencia o un deseo | 2027-03-12 |
| value | Pedirle a 2 agencias el registro de reclamos de la marca del último año, clasificado por tipo | Si los errores de copia llegan al 25% de los reclamos | 2027-03-12 |

## Ideas candidatas (no evaluadas)

- Que el informe salga con los números ya cargados y el gerente escriba solo el análisis (pedido de Gonzalo).
- Plantillas de informe por marca dentro de la plataforma.
- Variación contra la ola anterior calculada por la plataforma (hoy la calcula cada gerente en su Excel).
- Selección de frases de las narrativas para cada ficha de concesionario, con el contexto del resto de la narrativa.
- Planilla de avance de la ola que el gerente le pueda mandar a la marca (hoy la arma Ramiro a mano).

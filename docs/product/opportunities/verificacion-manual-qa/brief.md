---
created: 2026-12-20 13:56
status: framed
segment: agencias en plan Avanzado con 300 o más reportes por mes, al menos 30% de volumen automotriz y operación en Córdoba Capital (6 agencias, 74 licencias, unos 1.500 reportes por mes); universo de viabilidad: agencias automotrices de todo el país
personas: natalia-ferreyra, francisca-alvarez, valeria-dominguez, ruben-olivera, martin-sosa
---

# Oportunidad: Verificación manual de reportes en QA automotriz

Los analistas de QA de las agencias automotrices cruzan a mano cada narrativa con sus puntajes y con las condiciones vigentes de la marca. Ese trabajo no escala en los picos de lanzamiento y de cierre de trimestre: el 41% de los lotes se revisa en planillas fuera de la plataforma, 1 de cada 15 reportes aprobados llega con un error que encuentra la marca, y el informe se atrasa justo cuando las marcas piden recibirlo en 5 días hábiles en lugar de 9. Es urgente ahora porque hay dos marcas que lo pidieron por escrito, y porque la Jornada Anual de Agencias, en 5 meses, es la ventana para presentar lo que se haga.

## Segmento y personas

- Natalia Ferreyra (primary): lo sufre. Hace el cruce a mano, revisa con una planilla aparte y carga con los errores que llegan a la marca.
- Francisca Álvarez (tertiary): no lo sufre. Paga las consecuencias y decide el upgrade. Sirve como referencia provisoria para la viabilidad, aunque su agencia está fuera del segmento (Santiago, retail y banca).
- Valeria Domínguez (secondary): no lo sufre. Su agencia es chica y está en plan Inicial.
- Rubén Olivera (secondary): no lo sufre. Origina las inconsistencias pero no las detecta.
- Martín Sosa (negative): no lo sufre. Marca el límite del alcance: una marca que audita sin agencia queda fuera.
- Faltan:
  - Gerente de cuenta de una agencia automotriz: sufre el problema y es central, porque arma a mano el resumen en Word y negocia el plazo con la marca.
  - Responsable de calidad de red en la marca automotriz: sufre las consecuencias, porque recibe los errores y pidió bajar el plazo.
  - Dueño o gerente de operaciones de una agencia automotriz de Córdoba: tertiary del segmento, decide el upgrade.

## Señales

| Señal                                                                                                                                                                                                                                                                    | Provenance | Fuente                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | -------------------------------------------------------- |
| "Revisión de reportes" es la 2.ª categoría del portal de feedback en 12 meses: 140 pedidos del segmento. Los más repetidos son ver la narrativa al lado de cada puntaje, que la plataforma avise cuando no coinciden y poder cargar las promociones vigentes de la marca | real       | portal de feedback (información complementaria del caso) |
| El 27% de los comentarios negativos del segmento menciona el control de calidad: "leo cada narrativa dos veces", "en semana de lanzamiento no damos abasto", "el resumen para el cliente lo armo a mano en un Word"                                                      | survey     | encuesta trimestral a usuarios; n no informado           |
| El 41% de los lotes del segmento se exporta a una planilla durante la revisión, y mientras dura la revisión afuera cae la actividad en la plataforma                                                                                                                     | real       | datos de uso de la plataforma                            |
| Las reglas automáticas del plan Avanzado están configuradas en 2 de las 6 agencias; una las desactivó al mes por falsos positivos                                                                                                                                        | real       | configuración de la plataforma                           |
| En 1 de cada 15 reportes aprobados la marca encontró después un error que QA no había visto                                                                                                                                                                              | survey     | encuesta a managers de marca; n no informado             |
| Dos marcas pidieron por escrito bajar el plazo del informe de 9 a 5 días hábiles                                                                                                                                                                                         | real       | pedidos escritos de clientes                             |
| Upgrade de Avanzado a Corporativo en las agencias automotrices de todo el país: 4,8% de las cuentas en 12 meses                                                                                                                                                          | real       | facturación                                              |
| "IA" y "control de calidad" aparecen en las conversaciones de renovación sobre el plan Corporativo                                                                                                                                                                       | unverified | ventas; no hay registro de frecuencia                    |

## Resultado de negocio

- **Métrica principal: tasa de upgrade de Avanzado a Corporativo** en las agencias automotrices de todo el país. La base es 4,8% en 12 meses.
- **Métrica de guarda: retención en la renovación** en el mismo universo.
- Los ingresos por licencia se consideran una consecuencia de las dos anteriores, no un objetivo propio.
- **Restricción económica:** si las 6 agencias del segmento subieran a Corporativo, el ingreso adicional sería de unos USD 10.700 por año (74 licencias × USD 12 × 12 meses). Para recuperar USD 180.000, lo que se construya tiene que servir a todo el universo automotriz nacional, no solo a Córdoba.

## Restricciones

- Presupuesto máximo de USD 180.000.
- Presentación en la Jornada Anual de Agencias, dentro de 5 meses (alrededor de mayo de 2027).
- Facilidad de uso para analistas sin perfil técnico.
- Compatibilidad con los scorecards y el flujo actual de la plataforma.
- Privacidad de los empleados evaluados y de los datos de cada marca.
- Reglas éticas del mystery shopping: sin identificar a empleados de la competencia.
- El analista conserva la decisión final sobre cada reporte.
- Costo por reporte acotado.

## Creencias

Están registradas en `docs/product/overview.md`, que es el registro único.

- [opportunity: verificacion-manual-qa] [value] En las agencias del segmento, el cruce manual de narrativa, puntajes y condiciones de la marca es la causa principal de las demoras y de los errores que encuentra la marca; ni los datos faltantes del shopper ni el armado del informe pesan más. Se refuta si los analistas atribuyen la mayor parte del tiempo de revisión a otra tarea, si los lotes se exportan a planillas sobre todo para armar el informe, o si los errores que detectan las marcas son mayormente de otro tipo.
- [opportunity: verificacion-manual-qa] [viability] Los dueños de las agencias automotrices pagarían el upgrade a Corporativo (+USD 12 por usuario por mes) si reduce de forma visible los errores que encuentra la marca y el plazo de entrega, y el problema se repite fuera de Córdoba en suficientes cuentas automotrices del país como para recuperar USD 180.000. Se refuta si en conversaciones de compra los dueños no aceptan el precio, o si las agencias automotrices de otras plazas no muestran las mismas señales.
- Relacionadas a nivel producto: la que dice que el contenido dudoso pesa más que las fallas técnicas, que las señales de esta oportunidad debilitan porque hablan de inconsistencias y no de fraude; y la que dice que el salto a Corporativo se paga por control de calidad, de la que la creencia de viabilidad es la versión concreta.

## Agenda de investigación

| Creencia | Instrumento | Decisión que destraba | Para cuándo |
|---|---|---|---|
| viability: tamaño del universo | Datos propios: cuántas cuentas automotrices en plan Avanzado hay en el país, cuántas licencias tienen, y si fuera de Córdoba se repiten la exportación a planillas y los pedidos del portal | Si el universo puede recuperar USD 180.000. Si no alcanza, se achica la inversión o se amplía el universo antes de seguir | 2027-01-08 |
| value | Datos propios: qué hacen los analistas en los lotes que exportan (tiempo por reporte, tipo de rechazo, si la planilla se usa para revisar o para armar el informe); categorizar los 140 pedidos del portal; conseguir el n y el tipo de error de la encuesta a managers de marca | Si el centro del problema es el cruce narrativa–puntaje–condiciones o el armado del informe | 2027-01-15 |
| value | Encuesta a los analistas de QA y gerentes de cuenta de las 6 agencias, sobre en qué se va el tiempo de revisión en semana pico, con opt-in para entrevista | Cuánto pesa cada tarea, y el pool para entrevistar | 2027-01-29 |
| value | Entrevistas a analistas y gerentes de cuenta reclutados del opt-in, priorizando a quienes contradicen la creencia | Por qué el cruce no escala y qué hacen hoy; con eso se pasa a `/explore-solutions` | 2027-02-12 |
| viability | Conversaciones de compra con dueños de agencias automotrices de Córdoba y de otra plaza; empezar a registrar en ventas cada mención de control de calidad o IA | Si el precio de Corporativo se sostiene; con eso se decide qué presentar en la Jornada | 2027-02-19 |

## Ideas candidatas (no evaluadas)

- Capacidades integradas en la plataforma para el control de calidad (venía en el planteo inicial).
- Ver la narrativa al lado de cada puntaje (pedido del portal).
- Que la plataforma avise cuando la narrativa y el puntaje no coinciden (pedido del portal).
- Cargar las promociones vigentes de la marca para controlarlas (pedido del portal).
- Reglas automáticas de QA mejoradas (las actuales generan falsos positivos; lo que no alcanzó también es señal).
- "IA" para el control de calidad (aparece en las conversaciones de venta).

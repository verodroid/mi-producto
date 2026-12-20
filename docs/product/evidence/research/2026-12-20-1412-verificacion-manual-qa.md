---
source: secondary
method: web
date: 2026-12-20
question: ¿Qué ofrece el mercado en QA asistido de reportes de mystery shopping, cómo lo cobra, cómo se hace hoy el QA en la industria y qué tamaño tiene el universo automotriz fuera de Córdoba?
opportunity: verificacion-manual-qa
---

# Research: Verificación manual de reportes en QA automotriz

created: 2026-12-20 14:12

Búsqueda web en 4 carriles paralelos (competencia, pricing, prácticas de la industria, tamaño del universo), consultada el 2026-12-20. Casi todas las fuentes sobre QA con IA son material del propio proveedor; no hay benchmarks independientes. Esta investigación es evidencia sobre el **mercado**: no verifica ninguna creencia sobre los usuarios de Incógnita.

**Los 3 hallazgos que cambian decisiones:**

1. **El cruce genérico narrativa–puntaje ya es commodity.** SASSIE/HS Brands (más de 150 agencias según su sitio) lo anunció en oct-2025 y Checker lo incluye en todos sus planes. Lo que no ofrece nadie es **controlar el reporte contra las condiciones y promociones vigentes de la marca**, ni hay software de QA para agencias automotrices en español en AR/UY/CL. El espacio vacío está ahí.
2. **El mercado no cobra el QA con IA como plan superior.** Checker y SafetyCulture lo incluyen en todos los planes; según Bain (oct-2025) ningún proveedor de su muestra vende ya la IA como add-on separado. Cobrarlo vía el salto a Corporativo va contra la tendencia. El monto, en cambio, es bajo: +USD 12/usuario está por debajo de los add-ons de IA horizontales (USD 21–50) y pesa menos del 1% de una visita de USD 45.
3. **Fuera de Córdoba hay un orden de magnitud más de mercado, con riesgos.** Córdoba provincia es ~10–11% de las ventas 0km argentinas, mientras Córdoba Capital es ~22% de los reportes automotrices de Incógnita: la base está sobre-representada en Córdoba (inferencia). Riesgos: el 0km argentino cae 11,5% en 2026, algunas marcas auditan con personal propio (Kia) y la IA ya sustituye al shopper en el canal telefónico.

## Competidores directos

| Plataforma | Para quién | QA de reportes | IA en QA | Plan / precio | Fuente |
|---|---|---|---|---|---|
| SASSIE / HS Brands | Agencias (más de 150, cifra propia) | RuleZ: detección de respuestas imposibles (material 2013–2015); antifraude, GeoVerification | "Smart consistency checks" narrativa vs. encuesta y "Editor insight tools" anunciados el 23-oct-2025; caso Ironside: −25% del ciclo de edición, estimación temprana | Desconocido; el comunicado dice que no requiere "additional tools" | [verificado: https://hsbrands.com/hs-brands-unveils-ai-powered-evolution-of-mystery-shopping-and-brand-auditing/ — 2026-12-20]; [verificado: https://www.ironsidegroup.com/blog/transforming-mystery-shopping-with-ai-how-hs-brands-is-revolutionizing-customer-experience-measurement/ — 2026-12-20]; [verificado: https://site.sassieshop.com/ — 2026-12-20] |
| Checker | Agencias, CX, investigación de mercado (ejemplos de Italia, sitio en español) | Flujo de QC multietapa, asignación de revisores, auto-aprobación, reglas, antifraude GPS/EXIF | Checker AI revisa cada reporte al enviarse: inconsistencias, ortografía, deriva a humano | "Available on all Checker plans"; €50–115/mes según tercero | [verificado: https://www.checker-soft.com/checker-ai/ — 2026-12-20]; [verificado: https://www.itechguides.com/products/checker/ — 2026-12-20] |
| Shopmetrics | Agencias (NA y Sudamérica según su sitio) | "Correction, Cleansing, Validation" (G2); detalle no público | "AI Text Generation" (G2); Scheduling AI es de operación, no QA | Desconocido; "very pricey" en una reseña | [verificado: https://www.g2.com/products/shopmetrics/reviews — 2026-12-20] |
| Prophet | — | Desconocido | Desconocido | Desconocido | No encontrado en la web |
| Mysterya CX (Renascence) | Mystery shopping en AR, MX, BR | Panel de puntajes, visitas, fotos; no describe QA | No describe | Desconocido | [verificado: https://www.renascence.io/ar/products/mysterya-cx — 2026-12-20] |
| Grace Hill | Multifamily (servicio + software) | Verificación de calidad de texto, plagio y **texto generado por IA** | Sí, en su proceso propio | ~USD 40 por servicio (Capterra) | [verificado: https://www.capterra.com/p/266831/Grace-Hill-Mystery-Shopping/ — 2026-12-20] |

**Automotriz:** los jugadores específicos (Pied Piper PSI, J.D. Power, TÜV SÜD, Car Wars) venden servicio a marcas y concesionarios, no software a agencias [verificado: https://www.piedpiperpsi.com/psi/automotive-mystery-shopping/ ; https://www.jdpower.com/business/mexico-automotive-mystery-shopping/ — 2026-12-20]. Car Wars puntúa con LLMs el 100% de las llamadas de venta y servicio y se posiciona contra el mystery shop de USD 40–50 por llamada [verificado: https://www.carwars.com/home/resources/a/transform-your-dealerships-phone-proficiency-with-the-introduction-of-mystery-shop-scorecard.cfm — 2026-12-20]; CarEdge hizo "mystery shopping" con agentes de IA a 100 concesionarios [verificado: https://digitaldealer.com/news/inside-the-live-ai-car-shopping-demo-that-tested-100-dealerships-right-in-front-of-the-industry/170764/ — 2026-12-20]. Es una amenaza sustitutiva en canales remotos; la visita presencial sigue siendo humana.

**Qué prueba la competencia:** que el líder y un retador consideran el cruce narrativa–puntaje lo bastante valioso como para lanzarlo y venderlo, y que el dolor del editor existe en otras agencias. **Qué no prueba:** adopción, precisión, disposición a pagar, ni demanda en LatAm o en automotriz.

## Alternativas y no-consumo: cómo se hace hoy el QA

- **Flujo estándar:** scheduler → shopper → revisores de compliance → editor final que corrige, verifica fotos y recibos, devuelve al shopper y califica cada reporte de 1 a 10 [verificado: https://www.realitybasedgroup.com/?p=4540 — 2026-12-20]. En empresas grandes, "cien o más" editores part-time, a veces descoordinados con los schedulers [verificado: https://www.mysteryshopforum.com/read/6/164738/164754 — 2026-12-20; foro de shoppers, 2012].
- **La contradicción entre respuestas es criterio estándar de QA.** Quirks distingue "screening" (todo respondido) de "full quality review" (comentarios coinciden con puntajes): más rechazos antes, menos reportes cuestionados después [verificado: https://www.quirks.com/articles/mystery-shopping-reports-are-quality-and-timeliness-competing-priorities — 2026-12-20; artículo de 1999]. Intouch y Secret Shopper lo listan igual [verificado: https://www.intouchinsight.com/shop ; https://www.secretshopper.com/shoppers/shopper-blog/common-mistakes-from-editing — 2026-12-20].
- **Planillas:** la única fuente que las menciona es Checker: QA mayormente en Excel, un reporte a la vez, 5–8 min por reporte, y "la capacidad de QA, no los shoppers, limita los proyectos" [verificado: https://www.checker-soft.com/the-real-cost-of-manual-qa-in-mystery-shopping-and-how-to-fix-it/ — 2026-12-20; marketing del proveedor, escenario sin fuente].
- **Estándares:** MRS exige validación por chequeos informáticos y de lógica [verificado: https://www.mrs.org.uk/pdf/2013-01-14%20Mystery%20Shopping%20Research%20Guidelines.pdf — 2026-12-20]. Los códigos de MSPA Americas están detrás de login [verificado: https://www.mspa-americas.org/code-of-ethics/ — 2026-12-20].

**Benchmarks:**

| Dato | Valor | Fuente |
|---|---|---|
| Plazo por visita publicitado | 24–72 h | BMi, NMS, Shoppers' Critique, T-ROC [verificado vía snippets de búsqueda — 2026-12-20; marketing] |
| Rechazo inicial por validación | 8% | Quirks, 1999 [verificado — 2026-12-20; viejo, no automotriz] |
| Tiempo de QA por reporte | 5–8 min | Checker [verificado — 2026-12-20; hipotético] |
| Errores detectados por el cliente en reportes aprobados | Desconocido | — |
| Plazo de entrega exigido por marcas automotrices | Desconocido | — |

Los plazos publicitados son por visita individual; el "5 vs. 9 días hábiles" del brief es un informe consolidado. No son comparables.

**Ética y privacidad relevantes para el QA:** MRS prohíbe identificar o grabar a empleados de la competencia y exige aviso previo al personal propio; nombra explícitamente al vendedor automotriz con comisión [verificado: URL MRS arriba — 2026-12-20]. ESOMAR es más estricta: personal no identificable y sin grabación sin consentimiento [verificado: https://abep.org/wp-content/uploads/2024/01/04_Diretrizes_Esomar_Mystery_Shopping.pdf — 2026-12-20; versión 2009]. En Chile, la Ley 21.719 de datos personales se posterga al 15/10/2027 [verificado: https://www.garrigues.com/node/16427 — 2026-12-20]. Estas reglas también se chequean en cada reporte (inferencia).

## Pricing y modelos de negocio

- **Plataformas de mystery shopping para agencias** (Shopmetrics, SASSIE, Prophet, Intouch): no publican precios. Desconocido.
- **Las que publican:** Checker cobra mensual por cuenta con volumen de reportes (€50–115/mes) [verificado: https://www.itechguides.com/products/checker/ — 2026-12-20; tercero]; Secret View cobra por visita, €27,50–29,99 [verificado: https://www.secretview.io/en/pricing — 2026-12-20]; GoAudits USD 10–35/usuario/mes [verificado: https://goaudits.com/pricing/ — 2026-12-20]; SafetyCulture/Mitti USD 24–29/asiento con créditos de IA en todos los planes [verificado: https://mitti.com/pricing — 2026-12-20].
- **No se encontró ningún caso de QA o IA de reportes reservado a un plan superior.** Repsly vende reconocimiento de imagen como add-on [verificado vía snippet: https://www.getapp.com/operations-management-software/a/repsly/features/ — 2026-12-20].
- **Referencias de IA en SaaS B2B:** Zendesk Copilot USD 50/agente/mes [verificado: https://www.zendesk.com/pricing/ — 2026-12-20]; Freshdesk Freddy Copilot USD 29 [verificado: https://www.freshworks.com/freshdesk/pricing/ — 2026-12-20]; Microsoft 365 Copilot Business USD 21 [verificado vía snippet — 2026-12-20]; Intercom Fin USD 0,99 por resultado [verificado: https://fin.ai/pricing — 2026-12-20].
- **Tendencia:** Bain (oct-2025, más de 30 proveedores): ~35% subió el asiento e incluyó la IA, ~65% usa esquema híbrido, 0% la vende solo como add-on [verificado: https://www.bain.com/insights/per-seat-software-pricing-isnt-dead-but-new-models-are-gaining-steam/ — 2026-12-20].
- **Precio por visita automotriz:** USD 150–300 por shop en EE.UU. (T-ROC, proveedor) [verificado: https://trocglobal.com/mystery-shopping-cost/ — 2026-12-20]. En AR/UY/CL: desconocido. Pago a shoppers en Argentina ARS 4.500–23.000 por misión a feb-2024, desactualizado por inflación [verificado: https://www.iprofesional.com/negocios/400238-cuanta-plata-extra-se-puede-gana-en-argentina-como-cliente-espia — 2026-12-20].
- **Peso del upgrade (cálculo propio, supuestos ilustrativos):** con 3–10 usuarios y 300 visitas/mes, +USD 12/usuario equivale a USD 0,12–0,40 por visita, 0,3–0,9% de una visita de USD 45.

## Posicionamiento

**Saturado:** flujo de revisión por etapas, reglas de respuestas imposibles (desde 2013), antifraude por GPS/EXIF, IA genérica de consistencia narrativa–puntaje y de ortografía, analítica de sentimiento.

**Vacío según lo encontrado:**
1. Control contra las condiciones y promociones vigentes de la marca (el análogo existe en retail con imágenes de góndola: FORM, Repsly) [verificado: https://www.gospotcheck.com/product/image-recognition ; https://repsly.com/ai — 2026-12-20].
2. Software de QA para agencias en el vertical automotriz.
3. Oferta en español para agencias de AR/UY/CL con QA asistido.
4. Transparencia de la IA para el editor: explicación del flag, precisión y falsos positivos; nadie la muestra.

## Tendencias y tamaño del universo

- **Mercado de mystery shopping:** ~USD 2.310 M globales en 2025, crecimiento ~4,9% anual [verificado vía snippet: https://www.fortunebusinessinsights.com/mystery-shopping-services-market-111774 — 2026-12-20]; LatAm ~6,8% [https://marketintelo.com/report/mystery-shopping-market; fuente de baja calidad]. Solo orden de magnitud. AR, CL y peso automotriz: desconocido.
- **Concesionarias:** Argentina, 815 de 0km según ACARA (jun-2026) [verificado: https://www.iprofesional.com/autos/458459-inedito-mas-del-30-por-ciento-de-las-concesionarias-de-argentina-ya-venden-autos-chinos — 2026-12-20]; ~900–1.200 locales contando sucursales (inferencia). Uruguay, más de 160 empresas en ASCOMA [verificado: https://www.autoblog.com.uy/2025/12/ascoma-celebra-50-anos-defendiendo-la.html — 2026-12-20]. Chile: desconocido, probablemente cientos [conocimiento del modelo — verificar].
- **Distribución argentina (ventas sep-2025, ACARA):** Buenos Aires ~28%, CABA ~19%, Córdoba ~11%, Santa Fe ~9%, Mendoza ~4% [verificado: https://www.sitioandino.com.ar/economia/lideres-del-mercado-cuales-fueron-los-automoviles-mas-vendidos-septiembre-2025-n5709118/amp — 2026-12-20].
- **Ventas 0km:** Argentina 612.178 en 2025 (+47,8%), pero enero–noviembre 2026 −11,5% [verificado: https://www.perfil.com/noticias/amp/economia/los-patentamientos-crecieron-en-noviembre-pero-acumulan-una-caida-del-115-en-el-ano-aoqdH2E6rZAZ.phtml — 2026-12-20]. Chile ~320 mil proyectadas en 2026 (+3,8%) [verificado vía snippet: https://www.theclinic.cl/2026/12/03/ventas-vehiculos-noviembre-2026-anac-chile/ — 2026-12-20]. Uruguay récord de 71.442 en 2025 [verificado vía snippet — 2026-12-20].
- **Redes nuevas:** las marcas chinas suman más de 300 agencias base en Argentina [verificado: URL iProfesional arriba — 2026-12-20], más redes con estándares que auditar.
- **Quién audita:** Kia Argentina audita su red con personal propio y carga digital de evidencias [verificado vía snippet: https://mercado.com.ar/negocios/kia-argentina-distinguio-a-concesionarios-de-la-plata-y-cordoba-con-certificacion-2025 — 2026-12-20]. Qué marca contrata a qué proveedor: no es público.
- **Lectura (inferencia):** 23% de ~38.000 reportes son ~8.700 automotrices por mes; Córdoba Capital (~1.900) es ~22% de eso frente a ~10–11% de mercado de Córdoba provincia. Hay espacio fuera de Córdoba, pero la penetración real en otras plazas no se puede saber con fuentes públicas.

## Impacto en creencias

| Creencia (de overview.md) | Veredicto | Evidencia |
|---|---|---|
| #4 [opportunity: verificacion-manual-qa] [value] El cruce manual de narrativa, puntajes y condiciones es la causa principal de demoras y errores | No dice nada sobre las agencias del segmento; el contexto apoya débilmente | La contradicción entre respuestas es criterio estándar de QA (Quirks, Intouch, Secret Shopper) [verificado]. Checker dice que la capacidad de QA limita a las agencias y HS Brands habla de horas por reporte y −25% de edición [verificado; marketing y estimación temprana]. No hay datos públicos de errores ni plazos para contrastar "1 de cada 15" ni "5 vs. 9 días"; los plazos publicitados son por visita, no por lote. |
| #2 [opportunity: verificacion-manual-qa] [viability] Los dueños pagan +USD 12 y el problema se repite fuera de Córdoba | Mixto: contradice el empaquetado, apoya en parte el tamaño | Contradice cobrarlo vía upgrade: Checker y SafetyCulture lo incluyen en todos los planes y Bain no encuentra add-ons de IA separados [verificado]. Apoya el precio: +USD 12 está bajo los add-ons de USD 21–50 y pesa menos del 1% de la visita [verificado + cálculo propio]. Apoya el tamaño: fuera de Córdoba hay ~10 veces más concesionarias y ventas [verificado + inferencia]. No dice si las cuentas de otras plazas muestran las mismas señales. Riesgos: caída del 0km, auditoría propia de marcas. |
| #6 [product] [viability] El salto a Corporativo se compra principalmente por control de calidad | Contradice, a nivel mercado | El mercado entrena a las agencias a esperar QA con IA sin costo extra [verificado]. No dice nada sobre por qué suben las cuentas de Incógnita. |
| #5 [product] [value] Contenido dudoso pesa más que fallas técnicas | No dice nada | El antifraude por GPS/EXIF es estándar [verificado]; aparece la detección de narrativas escritas con IA (Grace Hill) [verificado]. |
| #1 [product] [value] Se van por inestabilidad, no por precio ni por un competidor | No dice nada; el riesgo sube | SASSIE y Checker lanzan QA con IA [verificado]: el supuesto de que no se van a un competidor se vuelve más frágil. |
| #3 [product] [value] Se quedan por la facilidad de carga y de QA | No dice nada | Sin evidencia de mercado sobre retención. |

## Qué sigue necesitando research primario

**Lo que una encuesta o datos propios pueden contar:**
- Cuánto pesa cada tarea del QA en semana pico en las 6 agencias, y qué se hace en los lotes exportados a planillas (#4).
- Cuántas cuentas automotrices en plan Avanzado hay fuera de Córdoba y si repiten la exportación a planillas y los pedidos del portal (#2).
- Qué tipo de error encuentra la marca en los reportes aprobados (#4).

**Lo que solo entrevistas pueden explicar:**
- Por qué el cruce no escala y si controlar las condiciones vigentes de la marca es la parte más difícil; pone a prueba el espacio vacío del hallazgo 1 (#4).
- Si los dueños pagarían el upgrade por QA cuando la competencia lo incluye sin costo, y qué herramientas comparan (#2, #6, #1).

**Pendientes de secundario que quedaron abiertos:** demos de SASSIE y Checker para ver la UX real del QA con IA; qué software usan las agencias de AR/UY/CL; conteo de concesionarias por provincia (listados del Banco Nación, ACARA) y en Chile (Anuario ANAC 2026).

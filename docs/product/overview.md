# Incógnita

mode: existing · commercial

Incógnita es una plataforma para gestionar programas de mystery shopping de punta a punta. Desde una web, la agencia diseña el cuestionario, asigna las visitas, recibe y controla los reportes de los shoppers y publica los resultados para su cliente. Los shoppers cargan cada visita desde una app móvil (puntajes, narrativa libre, fotos y audio), y el cliente final ve un tablero con puntajes por sucursal y los informes de la agencia. Está en el mercado desde 2019.

## Para quién

- **Quién compra:** agencias de investigación de mercado que corren programas de mystery shopping para marcas en Argentina, Uruguay y Chile. Contrata el dueño o el gerente de operaciones; el equipo recibe la plataforma configurada.
- **Quiénes la usan dentro de la agencia:** analistas de QA (los que más la usan, revisan cada reporte antes de que llegue al cliente), coordinadores de campo (asignan visitas y gestionan shoppers) y gerentes de cuenta (arman el informe y hablan con el cliente).
- **Quiénes la usan fuera de la agencia, sin pagar:** shoppers (solo la app de carga) y clientes finales (solo el tablero).
- **Segmento destacado:** agencias que auditan redes de concesionarios automotrices (visitas al salón, test drive, taller y benchmark de la competencia). Córdoba Capital es el segundo polo después del AMBA.

## Lo que sabemos

- Unas 140 agencias en AR, UY y CL procesan cerca de 38.000 reportes por mes (brief del caso).
- Por tamaño: el 64% de las cuentas procesa menos de 300 reportes por mes, el 29% entre 300 y 1.500, y el 7% más de 1.500. Ese 7% concentra el 52% de los reportes (brief del caso).
- El vertical automotriz es el 23% de los reportes. En Córdoba Capital hay 9 agencias y unos 1.900 reportes por mes de concesionarias (brief del caso).
- Modelo: suscripción mensual por usuario interno de la agencia, en 4 planes (Inicial → Profesional → Avanzado → Corporativo). Pasar de Avanzado a Corporativo cuesta +USD 12 por usuario por mes. Cada plan incluye un cupo de reportes y el excedente se cobra USD 0,35 por reporte (brief del caso).
- La agencia le traslada el costo a su cliente dentro del precio por visita, que en automotriz ronda los USD 45 (brief del caso).

## Creencias no verificadas

Ordenadas por impacto × incertidumbre. La primera es la próxima a atacar.

1. [product] [value] Las agencias que se van lo hacen principalmente porque el flujo es inestable: por fallas técnicas en la carga (fotos o audios perdidos, sincronización) y porque no pueden asegurar que lo que reporta el shopper sea confiable. No se van por precio ni por un competidor. Se refuta si en las salidas y bajas de plan predominan otras causas (precio, pérdida de clientes de la agencia, cambio a otra herramienta o a planillas). — prioridad en alza por [docs/product/evidence/research/2026-12-20-1412-verificacion-manual-qa.md] (2026-12-20): SASSIE y Checker ya lanzaron QA con IA, así que "no se van por un competidor" es más frágil; evidencia de mercado, no verifica la creencia.
2. [opportunity: verificacion-manual-qa] [viability] Los dueños de las agencias automotrices pagarían el upgrade a Corporativo (+USD 12 por usuario por mes) si reduce de forma visible los errores que encuentra la marca y el plazo de entrega, y el problema se repite fuera de Córdoba en suficientes cuentas automotrices del país como para recuperar USD 180.000. Se refuta si en conversaciones de compra los dueños no aceptan el precio, o si las agencias automotrices de otras plazas no muestran las mismas señales. — prioridad en alza por [docs/product/evidence/research/2026-12-20-1412-verificacion-manual-qa.md] (2026-12-20): el monto es bajo (menos del 1% de la visita) y fuera de Córdoba hay ~10 veces más mercado, pero ningún proveedor cobra el QA con IA como plan superior; el riesgo pasa del precio al empaquetado. Evidencia de mercado, no verifica la creencia.
3. [product] [value] Las agencias se quedan porque Incógnita les facilita el trabajo a los shoppers al cargar el reporte y a los analistas de QA al validarlo. No se quedan por el tablero que ve su cliente ni por el costo de migrar. Se refuta si las agencias que retienen atribuyen su permanencia a otra cosa, o si el uso de QA no distingue a las que se quedan de las que se van.
4. [opportunity: verificacion-manual-qa] [value] En las agencias del segmento, el cruce manual de narrativa, puntajes y condiciones de la marca es la causa principal de las demoras y de los errores que encuentra la marca; ni los datos faltantes del shopper ni el armado del informe pesan más. Se refuta si los analistas atribuyen la mayor parte del tiempo de revisión a otra tarea, si los lotes se exportan a planillas sobre todo para armar el informe, o si los errores que detectan las marcas son mayormente de otro tipo.
   — weakened by [docs/product/evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md] (2026-12-20): en semana pico pesa más la espera por datos faltantes que el cruce (54% de los analistas la pone primero; el cruce o las condiciones, 38%), salvo en los novatos (5 de 5 ponen primero el cruce o las condiciones). La planilla exportada sí se usa para cruzar. Los errores que reclama la marca se reparten mitad y mitad entre revisión y otros tipos. Datos orientativos (n = 26 analistas).
5. [product] [value] De las dos caras de la inestabilidad, la que hace perder agencias es no poder confiar en el contenido del reporte (visitas o fotos dudosas), más que las fallas técnicas. Se refuta si las agencias que se fueron mencionan sobre todo caídas y pérdidas de datos.
6. [product] [viability] *(propuesta, a confirmar)* Una agencia pagaría por tener garantías sobre la calidad del reporte: el salto a Corporativo (+USD 12 por usuario por mes) se compra principalmente por sus capacidades de control de calidad. Se refuta si las agencias que suben a Corporativo lo hacen por la analítica o por el cupo de reportes, o si las que tienen problemas de calidad no suben de plan. — plausibilidad en baja por [docs/product/evidence/research/2026-12-20-1412-verificacion-manual-qa.md] (2026-12-20): el mercado incluye el QA con IA en todos los planes (Checker, SafetyCulture; Bain no encuentra add-ons de IA separados); no dice por qué suben de plan las cuentas de Incógnita. Evidencia de mercado, no verifica la creencia.

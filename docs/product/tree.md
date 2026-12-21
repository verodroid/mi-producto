# Incógnita — árbol de producto
generated: 2026-12-21 17:51 · rebuilt from the files, never edited by hand

**Outcome:** not stated

## Oportunidades

- **Oportunidad: Verificación manual de reportes en QA automotriz** · `framed` · [brief](opportunities/verificacion-manual-qa/brief.md)
  - Creencias: 0 confirmadas · 1 contradicha o debilitada · 2 sin verificar
  - Evidencia: 1 research secundario ([2026-12-20-1412](evidence/research/2026-12-20-1412-verificacion-manual-qa.md)) · 1 encuesta analizada ([diseño](evidence/surveys/2026-12-20-1555-verificacion-manual-qa.md), [análisis](evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md)) · 1 guía de entrevista ([2026-12-20-1625](evidence/interview-guides/2026-12-20-1625-verificacion-manual-qa.md)) con 1 pretest sintético y 12 entrevistas reales, sintetizadas ([2026-12-20-1806](evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md))
  - Soluciones: not explored
  - Tests: none
- **Oportunidad: Reportes incompletos que vuelven a QA una y otra vez** · `framed` · [brief](opportunities/reportes-incompletos-qa/brief.md)
  - Creencias: 0 confirmadas · 0 contradichas o debilitadas · 2 sin verificar
  - Evidencia: la misma encuesta ([análisis](evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md)) y las mismas entrevistas ([síntesis](evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md)) de la oportunidad anterior
  - Soluciones: guía del chequeo de campo `chosen` · validar en la carga `chosen` · chequeo de campo en la plataforma `parked` · ciclo de devolución `parked` — [solutions](opportunities/reportes-incompletos-qa/solutions.md)
  - Tests: T1 `designed` · T2 `ready` · T3 `designed` · T4 `designed` — [tests](opportunities/reportes-incompletos-qa/solution-tests.md)
  - Funcionalidades:
    - **Validar en la carga** · spec · [spec](features/validacion-en-carga/spec.md) · [plan de exposición](features/validacion-en-carga/exposure-plan.md) (4 niveles, incremental) · [métricas](features/validacion-en-carga/metrics.md) (nivel 1, designed) · 2 críticas ([2026-12-21-1606](features/validacion-en-carga/reviews/2026-12-21-1606-critique.md), [2026-12-21-1615](features/validacion-en-carga/reviews/2026-12-21-1615-critique.md)) — riskiest belief not tested (declared): #13, T2 sin correr
- **Oportunidad: Informe de cada ola armado a mano** · `framed` · [brief](opportunities/armado-informe-marca/brief.md)
  - Creencias: 0 confirmadas · 0 contradichas o debilitadas · 2 sin verificar
  - Evidencia: la misma encuesta ([análisis](evidence/insights/2026-12-20-1734-verificacion-manual-qa-encuesta.md)) y las mismas entrevistas ([síntesis](evidence/insights/2026-12-20-1806-verificacion-manual-qa-entrevistas.md)) de la primera oportunidad
  - Soluciones: not explored
  - Tests: none

## Lo que muestra el árbol

- 1 funcionalidad: 1 cuelga de una oportunidad enmarcada, 0 de una mínima, 0 de ninguna
- 1 funcionalidad construida sobre una creencia riesgosa que nadie testeó: validar en la carga (#13)
- 0 pedidos vencidos sin nada registrado sobre qué pasó
- 2 oportunidades con evidencia detrás y sin soluciones comparadas: verificación manual en QA e informe armado a mano

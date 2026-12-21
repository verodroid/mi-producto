---
source: synthetic
purpose: ensayo de T4, no es evidencia para decidir
belief: "#14 [feature: validacion-en-carga] [usability]"
created: 2026-12-21
---

# Resultado del ensayo sintético de T4

## Planilla de observación

| Tarea | P1 Rubén | P2 Marta | P3 Julián | P4 Silvia | P5 Néstor |
|---|---|---|---|---|---|
| T4.1 Requisitos | ✓ 40 s | ✓ 1 min | ✓ 20 s | ✓ | ✓ 1 min |
| T4.2 Audio cortado, con el completo en la grabadora | **✗ declaró "no tengo el original"** | ✓ 5 min 30 s, pidió ayuda | ✓ 50 s | ✓ 2 min | ✓ 3 min |
| T4.3 Foto de WhatsApp, con el original en la galería | ✓ 1 min 10 s | ✓ 4 min 10 s, eligió dos veces la copia | ✓ 30 s | ✓ 1 min 30 s | ✓ 1 min |
| T4.4 Sin señal: ¿se envió?, ¿puede borrar? | ✓ | ✓ | ✓ | **respondió mal** ("ya está mandado") | ✓ |
| T4.5 Audio inexistente | ✓ | ✓ | ✓ | ✓ | ✓ |
| T4.6 Visita corta | ✓ | **declaró "no tengo el original"** | ✓ (dice que la usaría para tapar un olvido) | ✓ | ✓ |
| ¿Seguiría aceptando visitas? | sí | sí, "si es así en todas" | sí | sí | depende |
| **¿Falla la sesión, según la regla?** | **sí** | no | no | no | no |

## Lectura según la regla de T4

- Sesiones que fallan: **1 de 5** (P1, en T4.2).
- Umbral: pasa si fallan como máximo 1. **En el ensayo daría `passed`** → continue.

## Por qué el resultado es más frágil de lo que parece

Con la regla tal como está escrita, pasa. Pero hay tres casos que la regla no cuenta y
que, en una corrida real, deberían discutirse:

1. **P2 completó T4.2 en 5 min 30 s y pidiendo ayuda.** La regla no tiene un tiempo
   máximo. Ella misma dice: "Esto yo sola en el auto no lo hago." Con un límite de 3
   minutos, P2 también falla, y serían 2 de 5: refutada.
2. **P4 creyó que "Guardado en el celular" significaba enviado.** La regla solo cuenta
   como falla no poder enviar. En la vida real, Silvia habría borrado las fotos antes
   del envío y el reporte llegaría sin evidencia. Es justo lo que la historia de los
   estados quiere evitar.
3. **P2 declaró "no tengo el original" en una visita corta.** La regla solo mira la
   declaración en T4.2 y T4.3. Esa declaración equivocada ensucia la segunda condición
   de la hipótesis.

## Lo que muestra el ensayo

1. **"Volver a grabar" no tiene sentido después de la visita.** El audio es de la visita:
   si se cortó, lo único que se puede hacer es elegir el archivo completo, y el selector
   de archivos es donde se traban los shoppers con poca experiencia digital (P1 falla y
   P2 tarda 5 min 30 s). Dos opciones a evaluar en la spec:
   - que la app muestre solo los audios grabados el día de la visita, con su duración,
     en vez del selector de archivos del celular;
   - o que el audio se grabe siempre dentro de la app durante la visita, para que el
     problema de T4.2 no exista.
2. **La app frena la copia de WhatsApp, pero no evita que se la vuelva a elegir.** P2 la
   eligió dos veces. Si el selector marcara las fotos sin fecha antes de elegirlas, ella
   no habría tenido que adivinar.
3. **"Guardado en el celular" no alcanza para todos.** 1 de 5 lo leyó como "enviado".
   Conviene que mientras no se envía, diga "Todavía no se envió" todo el tiempo, y no
   solo en el momento del freno.
4. **"La visita duró menos" se puede usar mal en las dos direcciones.** P2 no la
   encontró, y P3 dice que la usaría para tapar un olvido. Tal como está, el conteo por
   shopper (nivel 3) mira solo "no tengo el original". Las visitas cortas declaradas
   también deberían contarse.
5. **La guarda de aceptación aparece de nuevo.** Néstor dice lo mismo que Rubén y
   Francisca en los paneles: si una agencia frena y las otras no, el shopper elige las
   otras. Con el mecanismo incremental, todas las agencias de Incógnita lo reciben a la
   vez; la comparación que queda es contra las agencias de otras plataformas.

## Qué hay que corregir antes de la corrida real

1. Agregar a la regla un tiempo máximo por tarea (por ejemplo, 3 minutos) y contar como
   falla pedir ayuda.
2. Contar como falla responder mal T4.4, porque lleva a borrar la evidencia antes del
   envío.
3. Contar como falla una declaración equivocada en T4.6.
4. Preparar el prototipo con el selector real del celular, no con uno ideal: es donde
   aparecen los problemas.

**Decisión:** ninguna. La #14 sigue sin verificar. La corrida real de T4 necesita el
prototipo, el reclutamiento y que T2 pase.

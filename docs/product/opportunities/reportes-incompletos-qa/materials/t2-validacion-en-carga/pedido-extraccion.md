# Pedido de extracción: devoluciones de reportes (T2 validacion-en-carga)

**Para qué:** medir qué parte de las devoluciones por datos faltantes se podría
haber detectado al enviar el reporte. No se construye nada; es una lectura de datos.

**Alcance**
- Cuentas automotrices, últimas 3 olas cerradas de cada cuenta.
- Todas las devoluciones (cada vez que un reporte pasó a "devuelto").
- Al menos 4 agencias. Si salen menos, avisar antes de extraer.

**Campos por devolución (obligatorios)**
| Campo | Para qué |
|---|---|
| id de devolución | identificar la fila |
| id de reporte / código de visita | unir con el reporte |
| agencia (id, no nombre) | controlar el mínimo de 4 agencias |
| tipo de visita (salón, test drive, taller, competencia) | duración mínima esperada del audio |
| fecha y horario declarados de la visita | comparar con la fecha y la hora de las fotos, también en visitas que cruzan la medianoche |
| **duración mínima de audio configurada** en el cuestionario de esa agencia, por tipo de visita (vacío si no hay) | la clave compara contra el mínimo de cada agencia, no contra uno del segmento |
| fecha de la devolución | orden |
| motivo de la devolución (opción elegida y texto libre, si hay ambos) | clasificar |
| **qué pasó después**: reenviado y aprobado · reenviado y devuelto de nuevo (con su motivo) · anulado · sin cambios | calcular la señal (b) |

**Campos por devolución (si existen, opcionales)**
- duración del audio del reporte al momento de la devolución (si no se puede, avisar: también se usa para calibrar los mínimos)
- si las fotos tenían fecha en sus metadatos, y cuál (fecha y hora)

**Muestra:** si hay más de 300 devoluciones, mandar todas; el muestreo aleatorio
lo hace la PM (ver la lectura del resultado). Formato: CSV, una fila por devolución,
sin nombres de shoppers, vendedores ni concesionarios.

**Pedido adicional: duración de los audios de reportes aprobados (obligatorio)**
No es para T2: sirve para calibrar los mínimos de audio sugeridos de la spec.
- Reportes aprobados sin devolución, de las mismas cuentas y olas.
- Por reporte: id de reporte, agencia (id), tipo de visita, duración del audio en
  minutos, y si hay más de un audio, la suma.
- Con eso se calcula el percentil 10 de la duración por tipo de visita.

**Reportes devueltos más de una vez:** mandar una fila por cada devolución, con
el mismo id de reporte. No agrupar.

*Revisado el 2026-12-21 después del ensayo sintético: el mínimo de audio pasó a
obligatorio y por agencia, y se agregó el horario de la visita.*

**Si no existe el campo "qué pasó después"**, avisar antes de extraer: el test
cambia de fuente.

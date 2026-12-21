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
| fecha de la visita declarada | comparar con la fecha de las fotos |
| fecha de la devolución | orden |
| motivo de la devolución (opción elegida y texto libre, si hay ambos) | clasificar |
| **qué pasó después**: reenviado y aprobado · reenviado y devuelto de nuevo (con su motivo) · anulado · sin cambios | calcular la señal (b) |

**Campos por devolución (si existen, opcionales)**
- duración del audio del reporte al momento de la devolución
- si las fotos tenían fecha en sus metadatos, y cuál
- duración mínima de audio configurada en el cuestionario, por tipo de visita

**Muestra:** si hay más de 300 devoluciones, mandar todas; el muestreo aleatorio
lo hace la PM (ver la lectura del resultado). Formato: CSV, una fila por devolución,
sin nombres de shoppers, vendedores ni concesionarios.

**Si no existe el campo "qué pasó después"**, avisar antes de extraer: el test
cambia de fuente.

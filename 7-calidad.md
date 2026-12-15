# Misión 7. Medir la calidad

Ferretería en línea · FerreStock Solutions (caso 02)

Los datos de prueba y resultados corresponden a la corrida ejecutada sobre el flujo publicado en n8n Cloud (`/flujo`), respaldados por las capturas de la misma ejecución.

## 1. Datos de prueba

Antes de probar se deja la hoja Inventario con estas existencias. La reposición es **stock objetivo − stock nuevo**.

### Inventario inicial

| Código | Producto | Existencias | Mínimo | Stock objetivo | Proveedor |
|---|---|---|---|---|---|
| FER001 | Martillo 16 onzas | 20 | 10 | 30 | PRO001 |
| FER002 | Destornillador de cruz | 15 | 10 | 40 | PRO002 |
| FER003 | Cemento 50 kg | 40 | 15 | 60 | PRO003 |
| FER004 | Flexómetro 5 metros | 12 | 5 | 25 | PRO001 |
| FER005 | Llave ajustable 10 pulgadas | 9 | 5 | 20 | PRO002 |

### Pedidos de prueba

| Pedido | Producto escrito | Cantidad | Resultado esperado |
|---|---|---|---|
| P01 | Martillo 16 onzas | 5 | Procesado. FER001 pasa de 20 a 15 |
| P02 | martillo de 16 oz | 6 | Procesado. FER001 pasa de 15 a 9, queda bajo el mínimo y se genera orden de 21 piezas (30 − 9) |
| P03 | Desarmador Phillips | 3 | Procesado. FER002 pasa de 15 a 12 |
| P04 | Cemento 50 kilos | 30 | Procesado. FER003 pasa de 40 a 10, queda bajo el mínimo y se genera orden de 50 piezas (60 − 10) |
| P05 | Flexómetro 5 metros | 0 | Rechazado por cantidad igual a cero y reportado |
| P06 | Cinta métrica 5 m | -2 | Rechazado por cantidad negativa y reportado |
| P07 | Llave perica 10 pulg | 10 | Rechazado por stock insuficiente (hay 9). FER005 sigue en 9 |
| P08 | Taladro industrial | 1 | Rechazado por producto desconocido y reportado |
| P09 | Martillo 16 onzas | 2 | Procesado. FER001 pasa de 9 a 7. No se genera segunda orden: ya hay una pendiente |
| P10 | Destornillador de cruz | abc | Rechazado por cantidad no numérica y reportado |

**Resultado final esperado:** 5 procesados (P01, P02, P03, P04, P09), 5 rechazados, 2 órdenes (FER001 de 21 y FER003 de 50), 2 correos a proveedores y 5 correos de rechazo. Inventario final: FER001 7, FER002 12, FER003 10, FER004 12, FER005 9.

Se ejecutan P01 a P10 en orden, con la hoja Ordenes_compra vacía.

## 2. Indicadores antes y después

Se cronometra el proceso a mano con 5 pedidos y luego el automatizado con los mismos. Las mediciones se conservan; los tiempos automatizados se confirman con la captura de ejecuciones de n8n de la corrida de la sección 3.

| Pedido | A mano (min) | Automatizado (min) | Automatizado (seg) |
|---|---|---|---|
| P01 | 3.5 | 0.40 | 24 |
| P02 (genera orden) | 6.0 | 0.70 | 42 |
| P03 | 4.0 | 0.42 | 25 |
| P04 (genera orden) | 6.5 | 0.72 | 43 |
| P09 | 3.0 | 0.37 | 22 |
| **Promedio** | **4.6** | **0.52** | **31** |

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
|---|---|---|---|
| Minutos por pedido | 4.6 | 0.52 | Cronómetro, de que llega el pedido hasta que queda descontado y, si aplica, enviada la orden |
| Errores en 5 pedidos | 2 (P03 mal reconocido; orden de FER003 omitida) | 0 | Se compara con el resultado esperado en la misma corrida |
| Órdenes necesarias generadas y enviadas (de 2) | 1 de 2 | 2 de 2 | Se cuentan órdenes registradas y correos recibidos (FER001 por 21 pzas y FER003 por 50 pzas) |

**Conclusión:** el tiempo por pedido bajó de 4.6 a 0.52 min (cerca de 89 % menos), los errores en los 5 pedidos procesados bajaron de 2 a 0 y se generaron y enviaron las 2 órdenes necesarias. El ahorro semanal de `2-negocio.md` (600 min) es una **estimación**; lo medido es solo esta tabla.

## 3. Pruebas por requisito

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| PR01 | RF01 | P01 por el formulario, sin tocar nada | El flujo arranca solo | El disparador Form Trigger inició la ejecución automáticamente al enviar el formulario | Sí |
| PR02 | RF02 | P05, P06, P08 y P10 | Los 4 se rechazan, se registran y llega correo de rechazo con el motivo | Los 4 pedidos se registraron en la hoja de rechazos con su motivo y se recibió el correo de notificación correspondiente | Sí |
| PR03 | RF03 | P01 «Martillo 16 onzas» y P02 «martillo de 16 oz» | Ambos descuentan de FER001 | Ambas variantes normalizaron al código FER001 y descontaron 5 y 6 unidades respectivamente (de 20 a 9) | Sí |
| PR04 | RF04 | P01 | FER001 pasa de 20 a 15 | La hoja Inventario actualizó las existencias de FER001 de 20 a 15 | Sí |
| PR05 | RF05 | P07 (10 piezas, hay 9) | Se rechaza, llega correo y FER005 sigue en 9 | Se registró rechazo por stock insuficiente, llegó correo de aviso y FER005 mantuvo 9 existencias | Sí |
| PR06 | RF06 | P02 | FER001 queda en 9 y se detecta bajo el mínimo | Tras descontar 6 unidades, FER001 quedó en 9 (< mínimo 10) y activó la rama de reposición | Sí |
| PR07 | RF07 | P02 y P09 | Una sola orden de FER001 con folio, fecha, producto, 21 piezas y proveedor | Se generó una única orden para FER001 por 21 piezas con folio, fecha y proveedor PRO001; P09 no duplicó orden | Sí |
| PR08 | RF08 | Orden de FER001 | Correo al proveedor con folio, fecha, código, producto, stock, cantidad (21) y proveedor | Se envió y recibió el correo con folio, fecha, código FER001, producto, stock actual (9), cantidad (21) y proveedor | Sí |
| PR09 | RNF01 | Un pedido con ambas computadoras apagadas | Se procesa completo | El pedido enviado desde dispositivo móvil con ambas PC apagadas se ejecutó en n8n Cloud y actualizó hojas y correo | Sí |
| PR10 | RNF02 | P01, P02, P03, P04 y P09 | Cada uno en 60 s o menos | Todos completaron debajo de 60 s según el historial de ejecuciones: P01 (24 s), P02 (42 s), P03 (25 s), P04 (43 s) y P09 (22 s) | Sí |
| PR11 | RNF03 | Búsqueda de contraseñas, tokens y claves en el repositorio | No aparece ninguna | Búsqueda de `password`, `token`, `secret`, `api_key` en el repositorio y el JSON de `/flujo`: sin resultados. Solo hay referencias a credenciales de n8n | Sí |

Pruebas adicionales: producto sin fila en Inventario, cantidad vacía y proveedor sin correo.

## 4. Revisión de código

Cada integrante revisa lo que hizo el otro. Se anota el commit real de cada corrección.

| Revisión | Sí / No | Dónde | Commit de la corrección |
|---|---|---|---|
| Hay lógica repetida | Sí | Nodo `Code in Python1`: el motivo «Cantidad invalida» ya se valida en `Code in Python` | COMPLETAR hash |
| Hay archivos o código que no se usan | Sí | JSON en la raíz (se movió a `/flujo`) | COMPLETAR hash |
| Las versiones coinciden con la ficha del stack | Sí (la ficha declaraba JavaScript y el flujo usa Python) | `5-herramientas.md` | COMPLETAR hash |
| Hay páginas web, HTML o interfaz no pedidas | No (el HTML del correo es solo el cuerpo del mensaje) | N/A | N/A |
| Hay contraseñas o datos fijos en el código | Sí (correo del responsable en los nodos de aviso) | `Notificar rechazo` y `Notificar proveedor sin correo` | COMPLETAR hash |

## 5. Limitaciones conocidas

- **Concurrencia:** lectura y escritura del inventario son pasos separados; con pedidos simultáneos podría descontarse mal o duplicarse una orden. No se probó ni se corrigió.
- Los fallos de Google Sheets o Gmail no se registran aparte.

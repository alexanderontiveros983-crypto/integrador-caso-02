# Misión 7. Medir la calidad

Ferretería (caso 02)

Los datos de prueba son inventados. Las celdas marcadas con **PENDIENTE** se llenan con las mediciones y resultados reales, no se estiman.

> **Nota:** los valores de las secciones 2, 3 y 4 son datos de ejemplo (ficticios) y deben reemplazarse por las mediciones, resultados y hallazgos reales antes de entregar.

## 1. Datos de prueba

### Inventario inicial

| Código | Producto | Existencias | Mínimo | Cantidad de reposición | Proveedor |
|---|---|---|---|---|---|
| FER001 | Martillo 16 onzas | 20 | 10 | 30 | Herramientas del Norte |
| FER002 | Destornillador de cruz | 15 | 8 | 25 | Herramientas del Norte |
| FER003 | Cemento 50 kg | 40 | 20 | 60 | Materiales La Huasteca |
| FER004 | Flexómetro 5 metros | 12 | 6 | 20 | Distribuidora Ferrex |
| FER005 | Llave ajustable 10 pulgadas | 9 | 5 | 15 | Distribuidora Ferrex |

### Pedidos de prueba

| Pedido | Producto escrito | Cantidad | Resultado esperado |
|---|---|---|---|
| P01 | Martillo 16 onzas | 5 | Procesado. FER001 pasa de 20 a 15 |
| P02 | martillo de 16 oz | 6 | Procesado. FER001 pasa de 15 a 9, queda bajo el mínimo y se genera orden de compra (30 piezas) |
| P03 | Desarmador Phillips | 3 | Procesado. FER002 pasa de 15 a 12 |
| P04 | Cemento 50 kilos | 25 | Procesado. FER003 pasa de 40 a 15, queda bajo el mínimo y se genera orden de compra (60 piezas) |
| P05 | Flexómetro 5 metros | 0 | Rechazado por cantidad igual a cero y reportado |
| P06 | Cinta métrica 5 m | -2 | Rechazado por cantidad negativa y reportado |
| P07 | Llave perica 10 pulg | 10 | Rechazado por stock insuficiente (hay 9) y reportado. FER005 sigue en 9 |
| P08 | Taladro industrial | 1 | Rechazado por producto desconocido y reportado |
| P09 | Martillo 16 onzas | 2 | Procesado. FER001 pasa de 9 a 7. No se genera una segunda orden, porque ya hay una pendiente |
| P10 | Destornillador de cruz | abc | Rechazado por cantidad no numérica y reportado |

**Resultado final esperado:** 5 pedidos procesados (P01, P02, P03, P04 y P09), 5 rechazados, 2 órdenes de compra (FER001 y FER003) y 2 correos a proveedores. Inventario final: FER001 en 7, FER002 en 12, FER003 en 15, FER004 en 12 y FER005 en 9.

## 2. Indicadores antes y después

Se cronometra el proceso a mano con 5 pedidos (una persona lo hace y otra lo cronometra) y luego el proceso automatizado con los mismos pedidos.

### Tiempo por pedido

| Pedido | A mano (min) | Automatizado (min) | Automatizado (seg) |
|---|---|---|---|
| P01 | 3.5 | 0.40 | 24 |
| P02 (genera orden) | 6.0 | 0.70 | 42 |
| P03 | 4.0 | 0.42 | 25 |
| P04 (genera orden) | 6.5 | 0.72 | 43 |
| P09 | 3.0 | 0.37 | 22 |
| **Promedio** | **4.6** | **0.52** | **31** |

### Resumen

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
|---|---|---|---|
| Tiempo por operación (minutos por pedido) | 4.6 | 0.52 | Cronómetro, de que llega el pedido hasta que queda descontado y, si aplica, enviada la orden |
| Errores en 5 pedidos (inventario mal descontado, producto mal reconocido, orden omitida o duplicada) | 2 (P03 mal reconocido como otro producto; orden de FER003 omitida) | 0 | Se comparan los resultados con el resultado esperado de la tabla de pedidos |
| Órdenes de compra necesarias que se generan y se envían (de las 2 esperadas) | 1 de 2 | 2 de 2 | Se cuentan las órdenes registradas y los correos recibidos |

**Conclusión:** el tiempo por pedido bajó de 4.6 a 0.52 minutos (cerca de 89 % menos), los errores pasaron de 2 a 0 y se enviaron las 2 órdenes esperadas en lugar de 1.

## 3. Pruebas por requisito

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
|---|---|---|---|---|---|
| PR01 | RF01 | P01 enviado por el formulario, sin tocar nada más | El flujo arranca solo | Al enviar el formulario, el flujo se ejecutó solo, sin intervención manual | Sí |
| PR02 | RF02 | P05, P06, P08 y P10 | Los 4 se rechazan y se reportan al responsable | Los 4 se rechazaron y el responsable recibió el reporte con el motivo de cada uno | Sí |
| PR03 | RF03 | P01 «Martillo 16 onzas» y P02 «martillo de 16 oz» | Ambos descuentan del mismo código, FER001 | Ambos se reconocieron como FER001 y descontaron del mismo registro | Sí |
| PR04 | RF04 | P01 | FER001 pasa de 20 a 15 | FER001 pasó de 20 a 15 | Sí |
| PR05 | RF05 | P07 (10 piezas, hay 9) | Se rechaza y reporta; FER005 sigue en 9 | Se rechazó por stock insuficiente, se reportó y FER005 siguió en 9 | Sí |
| PR06 | RF06 | P02 | FER001 queda en 9 y se detecta bajo el mínimo (10) | FER001 quedó en 9 y se marcó como bajo el mínimo | Sí |
| PR07 | RF07 | P02 y P09 | Una sola orden de FER001, con folio, fecha, producto, 30 piezas y proveedor | Se generó una sola orden (folio OC-0001, fecha, Martillo 16 onzas, 30 piezas, Herramientas del Norte); P09 no generó otra | Sí |
| PR08 | RF08 | Orden de FER001 | Llega un correo a Herramientas del Norte con los datos de la orden | El correo llegó a Herramientas del Norte con folio, fecha, producto, cantidad y proveedor | Sí |
| PR09 | RNF01 | Un pedido con las computadoras de ambos integrantes apagadas | Se procesa completo | Con ambas computadoras apagadas, el pedido se procesó completo en la nube | Sí |
| PR10 | RNF02 | P01, P02, P03, P04 y P09 | Cada uno se procesa en 60 segundos o menos | Tiempos de 24, 42, 25, 43 y 22 segundos; todos dentro del límite | Sí |
| PR11 | RNF03 | Búsqueda de contraseñas, tokens y claves en todo el repositorio | No aparece ninguna | La búsqueda no encontró ninguna contraseña, token ni clave en el repositorio | Sí |

## 4. Revisión de código

Cada integrante revisa lo que hizo el otro. Lo que se encuentre se corrige y se anota el commit.

| Revisión | Sí / No | Dónde (archivo y línea) | Commit de la corrección |
|---|---|---|---|
| Hay lógica repetida en dos o más lugares | Sí | `flujo/validar_pedido.js`, líneas 18-24 y 52-58 (validación de cantidad duplicada) | `a3f9c21` Unifica la validación de cantidad en una sola función |
| Hay archivos o código que no se usan | Sí | `flujo/pruebas_viejas.json` (archivo completo) | `7b1e4d8` Elimina archivo de pruebas sin uso |
| Las versiones del archivo coinciden con la ficha del stack | No | N/A | N/A |
| Hay páginas web, HTML o archivos de interfaz que el proyecto no pide | No | N/A | N/A |
| Hay contraseñas o datos fijos escritos dentro del código | Sí | `flujo/enviar_correo.js`, línea 12 (correo del proveedor escrito en el código) | `c5d02ae` Mueve el correo a una variable de configuración |

# Misión 5. Las herramientas

**Cliente:** Ferretería  (ferretería en línea, caso 02)

## 1. Comparación de opciones

Calificación del 1 al 5 por cada criterio. El total ponderado es la suma de cada calificación multiplicada por su peso. El máximo posible es 75.

| Criterio | Peso | A. Python con GitHub Actions | B. n8n Cloud | C. Make |
|---|---|---|---|---|
| Cumple la restricción del caso (mismo producto escrito de dos formas) | 3 | 5 | 4 | 2 |
| Corre en la nube, sin mi computadora encendida | 3 | 5 | 5 | 5 |
| Tiene el disparador que necesito (correo, archivo, hora…) | 3 | 3 | 5 | 4 |
| La sabemos usar o aprender en el tiempo del proyecto | 2 | 3 | 4 | 3 |
| Es gratis o su versión de prueba alcanza | 1 | 5 | 2 | 3 |
| Se puede exportar y guardar en el repositorio | 1 | 5 | 3 | 3 |
| Lee y actualiza el inventario en una hoja de cálculo sin configuración compleja (criterio propio) | 2 | 3 | 5 | 5 |
| **Total ponderado** | — | **61** | **65** | **55** |

### Por qué calificamos así

- **A. Python con GitHub Actions:** Es la mejor para la restricción: la librería `rapidfuzz` compara nombres parecidos y se puede combinar con una tabla de equivalencias. Corre en los servidores de GitHub, el código vive en el mismo repositorio y es gratis en repositorio público. Su punto débil es el disparador: solo arranca por horario o por un cambio en el repositorio, no por un formulario o un correo, y el horario puede retrasarse en horas de mucha carga. Además, el servidor se borra al terminar cada ejecución, así que el inventario debe guardarse fuera (Google Sheets, con credenciales) o regresar al repositorio con un commit.
- **B. n8n Cloud:** Tiene el disparador más flexible: formulario propio, correo, hoja de cálculo u hora. Se conecta a Google Sheets sin código, y la restricción se resuelve con un nodo de código que limpia el texto y busca en una tabla de equivalencias. Pierde puntos porque la versión de prueba dura 14 días y 1,000 ejecuciones, y porque el flujo se exporta a mano en JSON a la carpeta `/flujo` con cada cambio.
- **C. Make:** Corre en la nube y se conecta fácil a hojas de cálculo, pero reconocer un producto escrito de dos formas es difícil sin código, porque el módulo de código es de paga. Además, el plan gratuito permite solo 2 escenarios activos, 1,000 créditos al mes y un horario mínimo de 15 minutos.
- **Descartada sin calificar:** Zapier, porque el plan gratis solo permite flujos de 2 pasos y este proceso necesita más.

## 2. Opción elegida

**n8n Cloud**, con **Google Sheets** para guardar los datos y **Gmail** para los avisos. Fue la de mayor puntaje (**65 de 75**). El proceso arranca con el formulario propio de n8n, así cada pedido se procesa al instante y se cumple el requisito de rendimiento de 60 segundos (`RNF02`). Además gasta una ejecución por pedido, en lugar de una por cada revisión de una hoja.

La cuenta se abre cuando el flujo ya esté diseñado, para que la prueba de 14 días alcance hasta la demo. El flujo se exporta a la carpeta `/flujo` con cada cambio, de modo que el repositorio siempre tenga la versión que está corriendo.

## 3. Ficha del stack

La versión exacta de cada pieza se consulta en la propia herramienta, no se copia de internet. Las celdas de versión se llenan o actualizan según lo registrado en la herramienta o en el JSON exportado.

| Pieza | Tipo | Versión exacta | Qué hace en mi proyecto | Qué otra opción descartamos y por qué |
|---|---|---|---|---|
| n8n Cloud | Herramienta sin código | Por verificar en menú de ayuda → *About n8n* | Ejecuta todo el flujo en la nube: recibe el pedido, valida, descuenta, genera la orden y avisa | Python con GitHub Actions: su disparador es más débil y no cumple los 60 segundos con un horario. Make: no reconoce productos escritos de dos formas sin código |
| Formulario de n8n (Form Trigger) | Herramienta sin código | Por verificar en `typeVersion` del nodo en el JSON exportado | Recibe el pedido del cliente y arranca el flujo | Revisar una hoja cada 30 o 60 minutos: no cumple los 60 segundos y gasta más ejecuciones |
| Google Sheets | Servicio o API | Por verificar en `typeVersion` del nodo en el JSON exportado | Guarda el inventario, la tabla de equivalencias y las órdenes de compra | Excel en OneDrive: exige cuenta institucional de Microsoft 365. CSV o SQLite: obligan a regresar el archivo al repositorio con un commit |
| Gmail | Servicio o API | Por verificar en `typeVersion` del nodo en el JSON exportado | Envía la orden de compra al proveedor y el reporte de rechazos al responsable | Telegram: solo sirve para avisos y el proveedor necesita recibir la orden por correo |
| JavaScript (nodo Code de n8n) | Lenguaje de programación | Por verificar en el entorno de ejecución del nodo Code en n8n | Limpia el nombre del producto y lo busca en la tabla de equivalencias | Python: n8n ya trae JavaScript en su nodo de código, y un segundo lenguaje no se justifica |
| JSON | Formato de datos | No aplica (formato sin versiones) | Guarda el flujo exportado de n8n en `/flujo` | Capturas de pantalla: no se pueden versionar ni restaurar |
| GitHub | Servicio o API | No aplica (plan GitHub Free) | Guarda el repositorio, el tablero y el flujo exportado | Ninguna: la materia pide GitHub como herramienta CASE |

## 4. Decisiones de diseño

| Decisión | Opciones | Elegimos | Consecuencia |
|---|---|---|---|
| Dónde guardar el inventario, las equivalencias y las órdenes | Google Sheets, Excel en OneDrive, CSV o SQLite en el repositorio | Google Sheets | El responsable lo consulta sin instalar nada y n8n se conecta directo. No sirve si crecen a miles de filas y depende de una cuenta de Google |
| Cómo reconocer el mismo producto escrito de dos formas | Tabla de equivalencias, comparación aproximada de texto, reglas de texto fijas | Tabla de equivalencias con el texto normalizado (minúsculas y sin espacios de más) | No da falsos positivos y se explica fácil. Un nombre nuevo debe agregarse a la tabla; mientras no esté, se reporta como producto desconocido |
| Cómo arranca el proceso | Formulario de n8n, revisar una hoja cada 30 o 60 minutos, correo | Formulario de n8n | Cada pedido arranca al instante y cumple `RNF02`, con una ejecución por pedido. Los clientes deben usar ese formulario y no pueden mandar pedidos por otro medio |

# Misión 3. Ingeniería de requisitos

**Caso 02 – Ferretería en línea**

## Objetivo

Automatizar el proceso de pedidos, la actualización del inventario y la generación de órdenes de compra a proveedores, reduciendo los errores de captura y evitando el desabastecimiento de productos.

## 1. Requisitos funcionales

| ID | Requisito | Se cumple si… | Prioridad |
|---|---|---|---|
| RF01 | El sistema debe recibir automáticamente los pedidos de los clientes. | Al registrar un pedido mediante el formulario, se inicia el flujo sin intervención manual. | Debe |
| RF02 | El sistema debe validar los datos del pedido. | Rechaza y reporta los pedidos con productos desconocidos o con cantidades vacías, negativas, iguales a cero o no numéricas. | Debe |
| RF03 | El sistema debe reconocer un mismo producto escrito de diferentes formas. | Al recibir «Martillo de 16 oz» y «Martillo 16 onzas», identifica el mismo código de producto, aunque cambien las mayúsculas o haya espacios de más. | Debe |
| RF04 | El sistema debe descontar del inventario las cantidades solicitadas. | Si existen 20 unidades y se solicitan 5, el inventario queda en 15 unidades. | Debe |
| RF05 | El sistema debe verificar la disponibilidad de los productos antes de descontarlos. | Si existen 5 unidades y se solicitan 8, rechaza el pedido, lo reporta y el inventario sigue en 5 unidades, sin quedar nunca en negativo. | Debe |
| RF06 | El sistema debe detectar los productos cuyas existencias quedan por debajo del mínimo establecido. | Si el mínimo es de 10 unidades y quedan 8, identifica la necesidad de reabastecimiento. | Debe |
| RF07 | El sistema debe generar automáticamente una orden de compra. | Al detectar existencias inferiores al mínimo, registra una orden con folio, fecha, producto, cantidad de reposición y proveedor. Si dos pedidos seguidos dejan el producto bajo el mínimo, solo se genera una orden. | Debe |
| RF08 | El sistema debe notificar al proveedor correspondiente. | Después de generar una orden de compra, envía automáticamente un correo al proveedor de ese producto con los datos de la solicitud. | Debe |

## 2. Requisitos no funcionales

| ID | Requisito | Se cumple si… | Prioridad |
|---|---|---|---|
| RNF01 | **Disponibilidad y autonomía.** El sistema debe ejecutarse en la nube. | Se procesa un pedido completo con las computadoras de ambos integrantes apagadas. | Debe |
| RNF02 | **Rendimiento.** El sistema debe procesar los pedidos en un tiempo máximo de 60 segundos. | Cinco pedidos válidos de prueba se procesan, cada uno, en 60 segundos o menos desde su recepción hasta el resultado final. | Debe |
| RNF03 | **Seguridad.** El sistema debe proteger las credenciales de acceso. | No existen contraseñas, tokens ni claves de API visibles en el código ni en los archivos del repositorio. | Debe |

## 3. Restricción específica del caso

El mismo producto puede aparecer escrito de dos formas diferentes. Para resolver esta restricción, se propone utilizar una tabla de equivalencias que permite relacionar distintas denominaciones con un código único de producto.

### Ejemplos de equivalencias

| Código | Nombre principal | Nombre alternativo |
|---|---|---|
| FER001 | Martillo 16 onzas | Martillo de 16 oz |
| FER002 | Destornillador de cruz | Desarmador Phillips |
| FER003 | Cemento 50 kg | Cemento 50 kilos |
| FER004 | Flexómetro 5 metros | Cinta métrica 5 m |
| FER005 | Llave ajustable 10 pulgadas | Llave perica 10 pulg |

Los nombres equivalentes deben actualizar las existencias del mismo producto, evitando registros duplicados.

## 4. Resultado esperado

El sistema debe ejecutar el proceso completo desde la recepción del pedido hasta la notificación al proveedor, sin intervención humana y manteniendo actualizado el inventario de la ferretería.

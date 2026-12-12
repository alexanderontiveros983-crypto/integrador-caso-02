# Misión 6. Prueba de funcionamiento

Ferretería (caso 02)

**Herramienta:** n8n Cloud, con Google Sheets y Gmail (ver `5-herramientas.md`).

## 1. Diagrama del flujo

```mermaid
flowchart TD
    A(["1. Disparador: el cliente envía el pedido por el formulario"])
    B["2. Validar datos del pedido"]
    C{"¿Datos válidos?"}
    D["3. Identificar producto con la tabla de equivalencias"]
    E{"¿Producto reconocido?"}
    F{"4. ¿Hay existencias suficientes?"}
    G["5. Descontar inventario"]
    H{"6. ¿Quedó por debajo del mínimo?"}
    I{"¿Ya hay una orden pendiente de ese producto?"}
    J["7. Generar orden de compra"]
    K["8. Notificar al proveedor por correo"]
    R["9. Reportar pedido rechazado al responsable"]
    Z["Registrar el resultado del pedido"]
    FIN(["Fin"])

    A --> B
    B --> C
    C -->|No| R
    C -->|Sí| D
    D --> E
    E -->|No| R
    E -->|Sí| F
    F -->|No| R
    F -->|Sí| G
    G --> H
    H -->|No| Z
    H -->|Sí| I
    I -->|Sí| Z
    I -->|No| J
    J --> K
    K --> Z
    R --> Z
    Z --> FIN
```

## 2. Pasos del flujo

| Paso | Qué hace | Requisito |
|---|---|---|
| 1. Recibir pedido | El formulario envía el pedido y arranca el flujo sin intervención manual. | RF01 |
| 2. Validar datos | Revisa que haya producto y una cantidad válida (no vacía, negativa, cero ni texto). | RF02 |
| 3. Identificar producto | Normaliza el nombre y lo busca en la tabla de equivalencias para obtener el código. | RF03 |
| 4. Verificar disponibilidad | Compara la cantidad pedida con las existencias del producto. | RF05 |
| 5. Descontar inventario | Resta la cantidad pedida de las existencias. | RF04 |
| 6. Detectar bajo mínimo | Revisa si las existencias quedaron por debajo del mínimo. | RF06 |
| 7. Generar orden de compra | Registra la orden con folio, fecha, producto, cantidad de reposición y proveedor, si no hay una pendiente. | RF07 |
| 8. Notificar al proveedor | Envía el correo con la orden al proveedor del producto. | RF08 |
| 9. Reportar al responsable | Avisa de los pedidos rechazados: datos inválidos, producto desconocido o sin existencias. | RF02, RF05 |

## 3. Cómo se cumple la restricción del caso

El mismo producto puede venir escrito de dos formas. El flujo normaliza el nombre (minúsculas y sin espacios de más) y lo busca en la tabla de equivalencias de la hoja de cálculo, que relaciona cada denominación con un único código de producto. Si el nombre no está en la tabla, el pedido se rechaza como producto desconocido y se reporta, sin descontar nada.

## 4. Reporte final al responsable

Cuando un pedido se rechaza (cantidad vacía, texto, cero o negativa; producto desconocido; producto sin registro en inventario; stock insuficiente), se registra en la hoja Pedidos y el nodo `Notificar rechazo` envía un correo al responsable con folio, fecha, cliente, producto, cantidad y motivo. Cuando se genera una orden de compra, el proveedor recibe un correo con los datos de la orden.

## 5. Archivos del flujo y versiones

- Flujo exportado: [`/flujo/ferreteria_automatizacion_pedidos.json`](flujo/ferreteria_automatizacion_pedidos.json).
- Las versiones de los nodos del JSON coinciden con la ficha de `5-herramientas.md`.
- El JSON solo contiene referencias a credenciales de n8n; no incluye contraseñas ni tokens.
- Antes de importar en otra instancia: cambiar el correo del responsable en `Notificar rechazo` y `Notificar proveedor sin correo`.

## 6. Correcciones tras la revisión del docente (8 de diciembre de 2026)

| Hallazgo | Corrección |
|---|---|
| H1 Aviso de rechazo ausente | Nuevo nodo `Notificar rechazo`, conectado a `Append row in sheet2` y `Append row in sheet3` |
| H2 Reposición distinta | Se conserva `stock_objetivo − stock_nuevo` y se actualizan RF07/PR07 y los datos de prueba |
| H3 Fecha ausente en el correo | Se agregó la fila Fecha al correo de la orden |
| H4 Búsquedas vacías | `Always Output Data` en las búsquedas; rechazo «Producto sin registro en inventario»; nuevo `If4` y aviso si el proveedor no tiene correo |
| H5 Concurrencia | Limitación conocida: lectura y escritura del inventario son pasos separados. No se corrigió |
| H6 Cantidad «abc» o vacía | `Edit Fields` recibe la cantidad como texto y Python la rechaza como «Cantidad invalida», con aviso |

## 7. Cambio que pide el cliente (Revisión 2)

COMPLETAR cuando el docente lo indique: qué pidió el cliente, qué parte del flujo se modificó y en qué commit quedó.

## 8. Video

[Evidencia Ferreteria.mp4](Evidencia%20Ferreteria.mp4): se muestra el disparo del pedido, no se toca nada y se enseña el resultado.

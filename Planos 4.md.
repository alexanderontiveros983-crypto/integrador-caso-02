# Misión 4. Los planos

**Cliente:** Ferretería El Tornillo Feliz (caso 02)

## 1. Diagrama de casos de uso

Actores: el **cliente** y el **responsable de la ferretería** (personas), y el **proveedor**, la **hoja de cálculo** y el **servicio de correo** (sistemas o personas externas al sistema).

```mermaid
flowchart LR
    Cliente(["Cliente"])
    Responsable(["Responsable de la ferretería"])
    Proveedor(["Proveedor"])
    Hoja(["Hoja de cálculo"])
    Correo(["Servicio de correo"])

    subgraph SIS["Sistema de automatización de pedidos"]
        CU01("CU01 Registrar pedido")
        CU02("CU02 Validar pedido")
        CU03("CU03 Identificar producto")
        CU04("CU04 Verificar disponibilidad")
        CU05("CU05 Descontar inventario")
        CU06("CU06 Detectar bajo mínimo")
        CU07("CU07 Generar orden de compra")
        CU08("CU08 Notificar al proveedor")
        CU09("CU09 Reportar pedidos rechazados")
    end

    Cliente --> CU01
    CU01 --> CU02
    CU02 --> CU03
    CU03 --> CU04
    CU04 --> CU05
    CU05 --> CU06
    CU06 --> CU07
    CU07 --> CU08
    CU02 --> CU09
    CU03 --> CU09
    CU04 --> CU09
    CU09 --> Responsable
    CU08 --> Proveedor
    CU03 --- Hoja
    CU05 --- Hoja
    CU07 --- Hoja
    CU08 --- Correo
    CU09 --- Correo
```

| Caso de uso | Qué hace el sistema |
|---|---|
| CU01 Registrar pedido | Recibe el pedido que el cliente envía por el formulario y arranca el proceso solo. |
| CU02 Validar pedido | Revisa que el pedido tenga producto y una cantidad válida (no vacía, negativa, cero ni texto). |
| CU03 Identificar producto | Busca el producto en la tabla de equivalencias y obtiene su código, aunque venga escrito de otra forma. |
| CU04 Verificar disponibilidad | Comprueba que haya existencias suficientes antes de descontar. |
| CU05 Descontar inventario | Resta la cantidad pedida de las existencias del producto. |
| CU06 Detectar bajo mínimo | Revisa si las existencias quedaron por debajo del mínimo. |
| CU07 Generar orden de compra | Registra una orden con folio, fecha, producto, cantidad de reposición y proveedor, sin duplicar una pendiente. |
| CU08 Notificar al proveedor | Envía la orden por correo al proveedor del producto. |
| CU09 Reportar pedidos rechazados | Avisa al responsable de los pedidos con error, con producto desconocido o sin existencias. |

## 2. Diagrama de clases

```mermaid
classDiagram
    class Pedido {
        +String folio
        +Date fecha
        +String nombreProducto
        +int cantidad
        +String estado
        +validar() bool
    }
    class Producto {
        +String codigo
        +String nombrePrincipal
        +int existencias
        +int minimo
        +int cantidadReposicion
    }
    class Equivalencia {
        +String nombreAlternativo
        +String codigoProducto
        +buscarCodigo(nombre) String
    }
    class Inventario {
        +hayDisponibilidad(codigo, cantidad) bool
        +descontar(codigo, cantidad) void
        +estaBajoMinimo(codigo) bool
    }
    class OrdenCompra {
        +String folio
        +Date fecha
        +String codigoProducto
        +int cantidad
        +String estado
        +generar() void
        +existePendiente(codigo) bool
    }
    class Proveedor {
        +String nombre
        +String correo
    }
    class Notificador {
        +enviarOrden(orden) void
        +reportarRechazo(pedido, motivo) void
    }

    Pedido "*" --> "1" Producto : solicita
    Equivalencia "*" --> "1" Producto : nombra
    Inventario "1" o-- "*" Producto : contiene
    OrdenCompra "*" --> "1" Producto : repone
    OrdenCompra "*" --> "1" Proveedor : se envia a
    Producto "*" --> "1" Proveedor : lo surte
    Notificador ..> OrdenCompra : envia
    Notificador ..> Pedido : reporta
```

## 3. Tabla de trazabilidad

Cada requisito tiene su caso de uso, su clase y su paso del flujo (los pasos están definidos en `6-flujo.md`). Los requisitos no funcionales son transversales: afectan a todo el proceso y no a una sola clase.

| Requisito | Caso de uso | Clase | Paso del flujo |
|---|---|---|---|
| RF01 | CU01 Registrar pedido | Pedido | 1. Recibir pedido |
| RF02 | CU02 Validar pedido, CU09 Reportar pedidos rechazados | Pedido, Notificador | 2. Validar datos, 9. Reportar al responsable |
| RF03 | CU03 Identificar producto | Equivalencia, Producto | 3. Identificar producto |
| RF04 | CU05 Descontar inventario | Inventario, Producto | 5. Descontar inventario |
| RF05 | CU04 Verificar disponibilidad, CU09 Reportar pedidos rechazados | Inventario, Pedido, Notificador | 4. Verificar disponibilidad, 9. Reportar al responsable |
| RF06 | CU06 Detectar bajo mínimo | Inventario, Producto | 6. Detectar bajo mínimo |
| RF07 | CU07 Generar orden de compra | OrdenCompra, Proveedor | 7. Generar orden de compra |
| RF08 | CU08 Notificar al proveedor | Notificador, Proveedor | 8. Notificar al proveedor |
| RNF01 | Todos (transversal) | Todas | Todos |
| RNF02 | Todos (transversal) | Todas | 1 a 9 |
| RNF03 | Todos (transversal) | Todas | Todos |

**Verificación:** ningún requisito queda sin caso de uso, y las 7 clases (Pedido, Producto, Equivalencia, Inventario, OrdenCompra, Proveedor y Notificador) aparecen al menos una vez en la tabla.

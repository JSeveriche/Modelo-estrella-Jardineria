# Modelo-estrella-Jardineria
Modelo estrella BD
# Modelo Estrella - Ventas (Diagrama)

```mermaid
erDiagram
    HECHOS_VENTAS {
        INT ID_hecho PK
        INT ID_producto FK
        INT ID_categoria FK
        INT ID_tiempo FK
        INT ID_cliente FK
        INT cantidad
        DECIMAL(15,2) precio_unitario
        DECIMAL(15,2) importe_venta
    }

    DIM_PRODUCTO {
        INT ID_producto PK
        VARCHAR(15) CodigoProducto
        VARCHAR(70) nombre_producto
        VARCHAR(50) proveedor
        SMALLINT cantidad_en_stock
        DECIMAL(15,2) precio_venta
    }

    DIM_CATEGORIA {
        INT ID_categoria PK
        VARCHAR(50) Desc_Categoria
    }

    DIM_TIEMPO {
        INT ID_tiempo PK
        DATE fecha
        INT anio
        INT mes
        INT trimestre
    }

    DIM_CLIENTE {
        INT ID_cliente PK
        VARCHAR(50) nombre_cliente
        VARCHAR(50) ciudad
        VARCHAR(50) pais
        DECIMAL(15,2) limite_credito
    }

    HECHOS_VENTAS }o--|| DIM_PRODUCTO : "tiene"
    HECHOS_VENTAS }o--|| DIM_CATEGORIA : "pertenece"
    HECHOS_VENTAS }o--|| DIM_TIEMPO : "ocurre en"
    HECHOS_VENTAS }o--|| DIM_CLIENTE : "realiza"

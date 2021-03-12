## Diagrama de secuencia

![](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Diagrama_secuencia.PNG)

<details>   
 <summary>Código del diagrama</summary>

```mermaid
sequenceDiagram

    Cliente->>Sistema:  Solicitud de producto
    Sistema->>Inventario: Consultar existencia del producto
    
    Inventario-->>Sistema: Se verifica la existencia del producto
    Sistema-->>Cliente: Se da información del producto

    Cliente->>Sistema:  Solicita x cantidad de producto
    Sistema->>Inventario: Actualiza el inventario
    Sistema-)Inventario: Realiza el registro de la venta

    Inventario-->>Sistema: Solicita confirmación 
    Sistema-->>Cliente: Se confirma la solicitud

    Sistema--)Cliente: Genera un recibo
```    
</details>   

## Diagrama de estado

![imagen](https://github.com/inventario-ingesoft1-M/Inventario-ingesoft/blob/main/Diagrama_estado.PNG)

<details>   
 <summary>Código del diagrama</summary>

```mermaid
stateDiagram-v2

    [Inicio] --> Comprobar_ existencia_articulo
    Comprobar_existencia_articulo --> Cancelar_operación

    Comprobar_existencia_articulo --> Registrar_producto : verificar_existencias_producto
    Registrar_producto --> Registrar_venta 
    Registrar_venta --> Generar_factura
    Generar_factura --> Cliente
    
    Cancelar_operación --> [Fin]
    Cliente --> [Fin]

```
</details>
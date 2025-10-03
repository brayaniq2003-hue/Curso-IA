Estructura
Registros de información
Clientes
Id_cliente — type: numeric (PK)
Nombre — type: text
Email — type: text
Ciudad — type: text
Fecha_alta — type: text

Detalle_ventas
Id_venta - type: numeric (PK)
Id_producto - type: numeric (PK)
Nombre_producto — type: text
Cantidad - type: numeric 
Precio_unitario - type: numeric 
Importe - type: numeric 

Productos
id_producto - type: numeric (PK)
nombre_producto — type: text
categoria — type: text
precio_unitario - type: numeric 

ventas
id_venta - type: numeric (PK)
fecha - type: numeric 
id_cliente - type: numeric (PK)
nombre_cliente — type: text
email — type: text
medio_pago — type: text
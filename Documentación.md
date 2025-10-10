
📘 Documentación

1. Tema, problema y solución

Este proyecto simula la gestión de una tienda a partir de datos teóricos proporcionados por el tutor.   
El objetivo es disponer de un escenario de práctica para trabajar con conceptos de análisis, visualización y modelado, sin depender de fuentes externas ni datos sensibles.
Dentro de las problemáticas contamos con u áreas de oportunidad contamos con cuatro, estas se enumerarán junto con sus posibles soluciones

Áreas de Oportunidad de Mejora

I. Inconsistencia en Categorías de Productos

Algunos productos están mal categorizados. Por ejemplo, "Pepsi 1.5L" y "Fanta Naranja 1.5L" están en la categoría "Limpieza", cuando claramente pertenecen a "Alimentos" o "Bebidas".
Solución: Revisar y corregir las categorías de los productos para asegurar que estén correctamente clasificados.

II. Falta de Información en Medios de Pago

El campo medio_pago en el archivo de ventas podría ser más detallado. Actualmente, solo se usan términos como "tarjeta", "qr" y "transferencia". No se especifica el tipo de tarjeta (débito/crédito) ni detalles sobre las transferencias.
Solución: Agregar más detalles a los medios de pago para facilitar el análisis financiero y la segmentación de clientes.

III. Posible Falta de Stock o Productos con Baja Rotación

Algunos productos podrían tener baja rotación o no aparecer en las ventas recientes. Esto podría indicar falta de interés de los clientes o problemas de stock.
Solución: Analizar la frecuencia de ventas por producto y considerar promociones o descuentos para productos con baja rotación.

IV. Falta de Segmentación de Clientes

No hay información sobre la segmentación de clientes (ej. clientes frecuentes, clientes nuevos, etc.). Esto podría ayudar a personalizar estrategias de marketing.
Solución: Implementar un sistema de segmentación basado en la frecuencia de compras, monto gastado, etc.


2. Dataset de referencia: fuente, definición, estructura, tipos y escala de medición

Fuente: datos generados con fines educativos por el tutor.
Definición: base de datos que representan una entidad genérica, compuesta por varias tablas relacionadas (catálogo, usuarios, operaciones, detalle).

Ejemplo de tablas:

**Productos (`productos.csv`)** — ~100 filas  

#####

| Campo             | Tipo | Escala   | Origen     | Identificadores | 
|-------------------|------|----------|------------|-----------------|
| `id_producto`     | int  | Nominal  |Primarios   | Primary Key     |
|-------------------|------|----------|------------|-----------------|
| `nombre_producto` | str  | Nominal  |Secundarios |    No aplica    |
|-------------------|------|----------|------------|-----------------|
| `categoria`       | str  | Nominal  |Primarios   |    No aplica    |
|-------------------|------|----------|------------|-----------------|
| `precio_unitario` | bool | Razón    |Primarios   |    No aplica    |
|-------------------|------|----------|------------|-----------------|


**Ventas (`ventas.csv`)** — ~120 filas  

#####

| Campo             | Tipo | Escala    | Origen     | Identificadores | 
|-------------------|------|-----------|------------|-----------------|
| `id_venta`        | int  | Nominal   |Primarios   |   Primary Key   |
|-------------------|------|-----------|------------|-----------------|
| `fecha`           | int  | Intervalo |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|
| `id_cliente`      | int  | Nominal   |Primarios   |   Foreign Key   |
|-------------------|------|-----------|------------|-----------------|
| `nombre_cliente`  | str  | Nominal   |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|
| `email`           | str  | Nominal   |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|
| `medio_pago`      | str  | Nominal   |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|


**Detalle_ventas (`detalle_ventas.csv`)** — ~120 filas  

#####

| Campo             | Tipo | Escala   | Origen     | Identificadores | 
|-------------------|------|----------|------------|-----------------|
| `id_venta`        | int  | Nominal  |Primarios   |   Foreign Key   |
|-------------------|------|----------|------------|-----------------|
| `id_producto`     | int  | Nominal  |Primarios   |   Foreign Key   |
|-------------------|------|----------|------------|-----------------|
| `nombre_producto` | str  | Nominal  |Primarios   |    No aplica    |
|-------------------|------|----------|------------|-----------------|
| `cantidad`        | int  | Razón    |Primarios   |    No aplica    |
|-------------------|------|----------|------------|-----------------|
| `precio_unitario` | bool | Razón    |Primarios   |    No aplica    |
|-------------------|------|----------|------------|-----------------|
| `importe`         | bool | Razón    |Primarios   |    No aplica    |
|-------------------|------|----------|------------|-----------------|


**Clientes (`clientes.csv`)** — ~100 filas  

#####

| Campo             | Tipo |  Escala   | Origen     | Identificadores | 
|-------------------|------|-----------|------------|-----------------|
| `id_cliente`      | int  |  Nominal  |Primarios   |   Primary Key   |
|-------------------|------|-----------|------------|-----------------|
| `nombre_cliente`  | str  |  Nominal  |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|
| `email`           | str  |  Nominal  |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|
| `ciudad`          | str  |  Nominal  |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|
| `fecha_alta`      | int  | Intervalo |Primarios   |    No aplica    |
|-------------------|------|-----------|------------|-----------------|




3. Información, pasos, pseudocódigo y diagrama del programa (Sprint 1)

En esta etapa, el programa funciona como un visor interactivo de la documentación.
El usuario accede a la información clave desde un menú en la terminal.

Contenidos accesibles desde el menú

Tema, problema y solución.

Dataset de referencia (fuente y definición).

Estructura por tabla (columnas, tipo y escala de medición).

Escalas de medición (descripción y ejemplos).

Sugerencias y mejoras con IA asistida.

Salir.

Pasos

Cargar en memoria los textos/documentación.

Mostrar un menú numérico con las secciones.

Según la opción elegida, imprimir el texto correspondiente.

Permitir regresar al menú hasta seleccionar “Salir”.

Pseudocódigo

INICIO
  Cargar en memoria los textos/documentación para cada sección:
    - Tema, problema y solución
    - Dataset de referencia
    - Información, pasos, pseudocódigo y diagrama
    - Sugerencias y mejoras

  REPETIR
    MOSTRAR MENÚ:
      print("1) Tema, problema y solución")
      print("2) Dataset de referencia")
      print("3) Información, pasos, pseudocódigo y diagrama")
      print("4) Sugerencias y mejoras")
      print("0) Salir")

    LEER opción del usuario

    SEGÚN opción HACER
      CASO 1:
        Imprimir texto de "Tema, problema y solución"
        Preguntar: "¿Desea regresar al menú? (Sí/No)"
        SI respuesta es "No" ENTONCES
          Salir del programa
        FIN SI

      CASO 2:
        Imprimir texto de "Dataset de referencia"
        Preguntar: "¿Desea regresar al menú? (Sí/No)"
        SI respuesta es "No" ENTONCES
          Salir del programa
        FIN SI

      CASO 3:
        Imprimir texto de "Información, pasos, pseudocódigo y diagrama"
        Preguntar: "¿Desea regresar al menú? (Sí/No)"
        SI respuesta es "No" ENTONCES
          Salir del programa
        FIN SI

      CASO 4:
        Imprimir texto de "Sugerencias y mejoras"
        Preguntar: "¿Desea regresar al menú? (Sí/No)"
        SI respuesta es "No" ENTONCES
          Salir del programa
        FIN SI

      CASO 0:
        Salir del programa

      OTRO CASO:
        Mostrar mensaje: "Opción no válida. Intente nuevamente."
    FIN SEGÚN
  HASTA QUE opción sea 0
FIN


Diagrama de flujo

 ┌─────────────────────────┐
 │   Inicio del programa   │
 └───────────┬─────────────┘
             │
             ▼
 ┌─────────────────────────┐
 │  Mostrar mensaje        │
 │ "Bienvenido al Proyecto │
 │         Aurelion"       │
 └───────────┬─────────────┘
             │
             ▼
 ┌─────────────────────────┐
 │  Bucle Menú Principal   │◄─────────────┐
 └───────────┬─────────────┘              │
             │                            │
             ▼                            │
 ┌─────────────────────────┐              │
 │  Mostrar opciones del   │              │
 │    menú (leer ## )      │              │
 └───────────┬─────────────┘              │
             │                            │
             ▼                            │
 ┌─────────────────────────┐              │
 │ Ingresar opción (input) │              │
 └───────────┬─────────────┘              │
             │                            │
             ▼                            │
 ┌─────────────────────────┐              │
 │ Validar con             │              │
 │ value_correct()         │              │
 │ (¿numérico?)            │              │
 └───────────┬─────────────┘              │
        Sí   │    No                      │
             ▼                            │
     ┌───────────────┐       ┌─────────────────────────┐
     │ Guardar valor │       │ Error: "Debe ser número"│
     │ como 'opcion' │       │ volver a pedir          │
     └───────┬───────┘       └─────────────────────────┘
             │
             ▼
 ┌─────────────────────────┐
 │ ¿opcion == 0 ?          │
 └───────┬───────┬─────────┘
         │Sí      │No
         ▼        ▼
 ┌──────────────┐  ┌─────────────────────────┐
 │   Fin        │  │ mostrar_seccion(opcion) │
 │ (Salir loop) │  └───────────┬─────────────┘
 └──────────────┘              │
                               ▼
                 ┌─────────────────────────┐
                 │ Buscar sección ##       │
                 │ con regex en documento  │
                 └───────────┬─────────────┘
                             │
                             ▼
                 ┌─────────────────────────┐
                 │ ¿Tiene subtítulos ### ? │
                 └───────┬───────┬─────────┘
                         │Sí      │No
                         ▼        ▼
            ┌─────────────────┐   ┌─────────────────┐
            │ mostrar_subtit. │   │ Mostrar bloque  │
            │ (menú interno)  │   │ completo        │
            └───────┬─────────┘   └─────────────────┘
                    │
                    ▼
          ┌─────────────────────────┐
          │  Bucle Subtítulos       │◄───────────────┐
          └───────────┬─────────────┘                │
                      │                              │
                      ▼                              │
          ┌─────────────────────────┐                │
          │ Mostrar lista de ###    │                │
          │ y pedir opción          │                │
          └───────────┬─────────────┘                │
                      │                              │
                      ▼                              │
          ┌─────────────────────────┐                │
          │ Validar con index_corr. │                │
          │ (numérico y rango)      │                │
          └───────────┬─────────────┘                │
                      │                              │
                      ▼                              │
          ┌─────────────────────────┐                │
          │ ¿opcion_sub == 0 ?      │                │
          └───────┬───────┬─────────┘                │
                  │Sí      │No                        │
                  ▼        ▼                          │
          ┌──────────────┐  ┌───────────────────────┐ │
          │ Volver al    │  │ Llamar option_list()  │ │
          │ menú principal│ │ mostrar contenido ### │ │
          └──────────────┘  └───────────────────────┘ │
                                                      │
                                                      ▼
                                      ┌─────────────────────────┐
                                      │  Pausa (Enter)          │
                                      └───────────┬─────────────┘
                                                  │
                                                  ▼
                               (Regresa al menú principal)



4. Sugerencias y mejoras aplicadas con IA asistida

Separar la documentación en plantillas reutilizables y desacoplarla del menú principal.







# Proyecto Final: Productos de Datos Batch y Real Time

Este repositorio contiene 02 Productos de datos con arquitectura medallón (bronce → plata → oro) en Databricks Free Edition, con cómputo serverless y Unity Catalog como resultado del curso de especialización: Ingeniería de Datos e IA con Databricks (19.ª ed.)

|Producto|Tipo|Ejecución|
|---|---|---|
|Comercial|Batch: clientes, productos y ventas con historial SCD2|Job_Comercial, programado cada 24 h|
|Telemetría|Real time: lecturas de sensores de temperatura|Job_Telemetria, trigger de llegada de archivo|

## Estructura de carpetas

Cada producto de datos tiene su carpeta en ProductosDeDatos/ y sus notebooks en números del nombre indican el orden de ejecución; el 9 es para reiniciar.

```text
├── README.md
└── ProductosDeDatos/
    ├── Comercial/resources/notebook/
    │   ├── 0.Nb_Configuracion
    │   ├── 1.Nb_Bronce_Comercial
    │   ├── 2.1.Nb_Plata_Clientes_SCD2
    │   ├── 2.2.Nb_Plata_Productos_SCD2
    │   ├── 2.3.Nb_Plata_Ventas
    │   ├── 3.Nb_Oro_Comercial
    │   └── 9.Nb_Reiniciar_Comercial
    └── Telemetria/resources/notebook/
        ├── 0.Nb_Configuracion
        ├── 1.Nb_Bronce_Telemetria
        ├── 2.Nb_Plata_Telemetria
        ├── 3.Nb_Oro_Telemetria
        └── 9.Nb_Reiniciar_Telemetria
```
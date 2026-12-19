# Proyecto Final: Productos de Datos Batch y Real Time con arquitectura medallón

Este repositorio contiene 02 Productos de datos construidos con capas bronce → plata → oro sobre Unity Catalog en Databricks Free Edition, con cómputo serverless y Unity Catalog como resultado del curso de especialización: Ingeniería de Datos e IA con Databricks (19.ª ed.)

| Producto | Tipo | Qué hace | Ejecución |
|---|---|---|---|
| **Comercial** | Batch | Clientes, productos y ventas de una tienda: limpia, quita duplicados, guarda el historial SCD2 de clientes y productos, une las ventas con la versión vigente y calcula métricas | `Job_Comercial`, trigger programado cada 24 h |
| **Telemetría** | Real time | Lecturas de sensores de temperatura: limpia, quita duplicados y calcula métricas por dispositivo | `Job_Telemetria`, trigger de llegada de archivo |

Autor: Enrique Mosqueira

---

## Estructura

```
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

Los números indican el orden de ejecución. El `9` es el notebook de reinicio y no forma parte de ningún job.

---

## Producto 1 · Comercial

### Objetos de Unity Catalog

| Objeto | Nombre |
|---|---|
| Catálogo | `comercial` |
| Schemas | `landing`, `bronce`, `plata`, `oro` |
| Volumen | `comercial.landing.archivos`, con las carpetas `clientes/`, `productos/` y `ventas/` |

### Flujo

```
bronce_comercial
      ├──► plata_clientes_scd2  ──┐
      └──► plata_productos_scd2 ──┴──► plata_ventas ──► oro_comercial
```

### Resultados de validación (sección 3.8)

| Tabla | Resultado |
|---|---|
| `bronce.clientes` / `bronce.productos` / `bronce.ventas` | 100 filas cada una |
| `plata.clientes` | 64 versiones · 37 vigentes · 9 descartadas |
| `plata.productos` | 47 versiones · 19 vigentes · 9 descartadas |
| `plata.ventas` | 70 ventas · 20 descartadas · monto total 3 530 000 |
| `oro.ventas_diarias` | 10 filas, 7 ventas por día |
| `oro.ranking_productos` | Top 3: Leche Entera 6 U, Café Molido 500 G, Aceite De Oliva 1 L |
| `oro.ventas_por_ciudad` | Ciudad líder: Cartagena |

---

## Producto 2 · Telemetría

### Objetos de Unity Catalog

| Objeto | Nombre |
|---|---|
| Catálogo | `telemetria` |
| Schemas | `landing`, `bronce`, `plata`, `oro` |
| Volúmenes | `telemetria.landing.eventos` (llegada) · `telemetria.bronce.checkpoints` (checkpoints) |

### Flujo

```
bronce_telemetria ──► plata_telemetria ──► oro_telemetria
```

### Resultados de validación (sección 4.7)

| Tabla | Resultado |
|---|---|
| `bronce.lecturas` | 200 filas |
| `plata.lecturas` | 160 lecturas válidas · 40 por sensor · 20 descartadas |
| Lecturas en alerta (> 30 °C) | 65 |
| `oro.ultima_lectura_dispositivo` | 4 filas |

---

## Decisiones de implementación

**Marca de agua en plata (Comercial).** El historial SCD2 depende del orden, así que plata no puede reprocesar días ya aplicados. Se usa la `fecha_actualizacion` más reciente ya registrada en plata (`MAX(FechaInicio)`) como marca de agua, y los días pendientes se procesan de uno en uno en orden ascendente. No se creó una tabla de control: el estado se deduce de la propia tabla de plata.

**Ventas sin marca de agua.** `plata.ventas` se reconstruye procesando todo bronce en cada ejecución. No hace falta marca de agua porque el `MERGE ... WHEN NOT MATCHED THEN INSERT` por `VentaId` impide cualquier inserción repetida.

**Doble deduplicación en Telemetría.** Cada archivo trae un duplicado interno y una lectura reenviada del archivo anterior. El primero cae en el mismo micro-batch y lo elimina `ROW_NUMBER`; el segundo llega en otro micro-batch y solo lo atrapa el `MERGE` por `LecturaId` contra la tabla.

**Comentarios de columna en oro.** Un CTAS no admite lista de columnas: el esquema se deduce de la consulta. Por eso los `COMMENT` de las tablas de oro se aplican con `ALTER COLUMN` dentro de la misma celda, después del `CREATE OR REPLACE`, para que vuelvan a aplicarse en cada reconstrucción.

**Schema evolution de `marca`.** La columna aparece en los archivos de productos desde el día 6. Bronce la absorbe con `mergeSchema`; plata la agrega con `ALTER TABLE ... ADD COLUMNS` la primera vez que se detecta. Las versiones anteriores quedan con `Marca` en NULL, así que el paso de NULL a dato se detecta como cambio gracias al operador null-safe `<=>` y genera versión nueva.

**Los notebooks de reinicio no borran archivos.** Eliminan tablas y, en Telemetría, también los checkpoints — tabla y checkpoint siempre juntos, porque borrar solo la tabla haría que el stream no volviera a leer nada. Los CSV se dejan en los volúmenes para poder reconstruir todo con un solo `Run now`.

---

## Reconstruir desde cero

1. Ejecutar `9.Nb_Reiniciar_*` con `alcance = bronce` y `confirmar = SI`
2. Ejecutar `0.Nb_Configuracion` del producto
3. `Run now` del job correspondiente

En Comercial, un solo `Run now` reprocesa los 10 días en orden, porque los notebooks de plata recorren todos los días pendientes.
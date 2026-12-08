# Lecture 3: modelo relacional

<div align="justify">

Caso **TiendaNova**: a partir de un archivo plano se arma un modelo relacional en Python, se valida y se carga en Power BI.

**Entrada:** `ventas_dataset_limpio.csv`, una fila por producto vendido. **Salida:** `modeloVentas_laroga.xlsx`, una hoja por tabla.

## Modelo

| Tabla | Tipo | Filas | Clave primaria | Claves foráneas |
|---|---|---:|---|---|
| Clientes | Dimensión | 47 | `cliente_id` | — |
| Productos | Dimensión | 30 | `producto_id` | — |
| Tickets | Hechos (encabezado) | 173 | `ticket_id` | `cliente_id` |
| DetalleTickets | Hechos (líneas, tabla puente) | 400 | `detalle_id` | `ticket_id`, `producto_id` |

En Power BI: tres relaciones uno a muchos (Clientes → Tickets, Tickets → DetalleTickets, Productos → DetalleTickets).

## Hallazgos

- **`monto_total` no coincide con el detalle en ningún ticket:** el dataset es de ejemplo. Sumar `monto_total` y sumar cantidad × precio no da lo mismo; hay que elegir una medida y aclararlo.
- **Hay nombres de producto compartidos** por productos distintos: la clave tiene que ser siempre `producto_id`.
- **Diferencias con el modelo de referencia de la clase** (`modeloVentas.xlsx`): la clave del ticket se llama igual en las dos tablas (`ticket_id`), para que Power BI detecte la relación; y la referencia tiene 27 tickets sin líneas y un cliente sin compras, que no están en el archivo plano.

![Modelo en Power BI](M3_L3_modelo_PowerBI.png)

## Archivos

| Archivo | Contenido |
|---|---|
| `M3_L3_Modelo_relacional_laroga.ipynb` | Notebook: carga, entidades, claves, validación, exportación y comparación |
| `ventas_dataset_limpio.csv` | Archivo plano de la clase |
| `modeloVentas_laroga.xlsx` | Modelo propio |
| `modeloVentas.xlsx` | Modelo de referencia de la clase |
| `M3_L3_Modelo_relacional_laroga.pbix` · `M3_L3_modelo_PowerBI.png` | Modelo cargado en Power BI |

</div>

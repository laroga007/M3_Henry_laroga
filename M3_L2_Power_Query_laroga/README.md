# Lecture 2: Power Query

<div align="justify">

Limpieza y transformación de datos en Power Query con el caso **ElectroNova**.

**Datos:** `ventas_producto.csv`, 6 ventas de productos electrónicos con errores típicos de carga: categorías escritas de distintas formas ("Pantallas" y "pantallas"), espacios sobrantes, una cantidad vacía y una fecha vacía.

## Pasos en Power Query

| Paso | Qué hace |
|---|---|
| Tipos de datos | Fecha, número entero y decimal según cada columna |
| Columnas duplicadas | Se conservan Producto y Categoría originales, y se trabaja sobre las copias |
| Texto recortado y Mayúscula inicial | Normalizan las copias: `Producto_estandarizado` y `Categoria_estandarizada` |
| Columna personalizada `Observación` | Marca cada fila: "Completa", "Sin cantidad" o "Sin fecha" |
| Duplicados exactos quitados | Elimina filas repetidas |

**Decisión:** las filas con datos faltantes no se borran ni se completan con un valor inventado. Se conservan y se marcan en `Observación`, para que quien use la tabla decida cómo tratarlas.

![Pasos en Power Query](electronova_01_pasos_power_query.png)

![Tabla final](electronova_02_tabla_final.png)

## Archivos

| Archivo | Contenido |
|---|---|
| `M3_L2_electronova_laroga.pbix` | Consulta con todos los pasos |
| `ventas_producto.csv` | Datos de la lecture |
| `electronova_01_pasos_power_query.png` · `electronova_02_tabla_final.png` | Capturas |

</div>

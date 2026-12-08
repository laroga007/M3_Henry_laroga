# Lecture 4 · DAX y KPIs · SmartRetail

<div align="justify">

**Caso:** SmartRetail, cadena de retail con 4 sucursales en Argentina. Dataset `smartretail_ventas.csv`: 100 ventas (una por día, del 1/1 al 10/4/2023), 5 categorías con un producto cada una, precio y costo fijos.

**Objetivo de la lecture:** crear medidas DAX y presentarlas como KPIs, con una regla de negocio expresada en color (semáforo).

## Medidas DAX

| Medida | Definición | Valor |
|---|---|---:|
| Ventas_Totales | `SUM(Ingreso_Total)` | $81.990 |
| Ganancia_Total | `SUM(Ganancia_Bruta)` | $27.830 |
| Margen_Promedio | `DIVIDE([Ganancia_Total], [Ventas_Totales])` | 33,94 % |
| Unidades_Total | `SUM(Unidades_Vendidas)` | 400 |
| Ticket_Promedio | Ventas totales / cantidad de ventas | $819,90 |
| Unidades_Promedio | Promedio de unidades por venta | 4 |
| Precio_Promedio | Ventas totales / unidades vendidas | $204,98 |
| ColorMargen | Semáforo: margen menor al 20 % en rojo; desde 20 %, verde | — |

El margen se calcula como ganancia total sobre ventas totales, no como promedio de los márgenes de cada venta.

## Dashboard

![Dashboard SmartRetail](smartretail_02_dashboard_kpis.png)

- **KPIs principales:** ventas, ganancia, margen (con semáforo) y unidades. **Secundarios:** ticket, unidades y precio promedio.
- **Margen por categoría:** Juguetería 40,0 % · Moda 37,5 % · Electrodomésticos, Hogar y Tecnología 33,3 %.
- **Matriz por sucursal:** las mismas medidas en el contexto de cada sucursal. Los márgenes van de 33,5 % (Ushuaia) a 34,4 % (Salta).

**Lectura:** el margen depende del producto, no de la sucursal. Cada categoría tiene un solo producto con precio y costo fijos, así que las diferencias entre sucursales se explican solo por la mezcla de productos que venden.

**Semáforo:** se usó la regla de la lecture (margen menor al 20 % en rojo). Con estos datos todas las categorías y sucursales la superan, y el título del gráfico lo dice.

## Archivos

| Archivo | Contenido |
|---|---|
| `M3_L4_smartretail_laroga.pbix` | Medidas y dashboard |
| `smartretail_ventas.csv` | Datos de la lecture |
| `smartretail_01_control_medidas.png` | Control de las medidas en una tabla |
| `smartretail_02_dashboard_kpis.png` | Dashboard final |

</div>

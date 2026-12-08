# Lecture 5 · Parámetros y seguridad por filas (RLS)

<div align="justify">

La lecture tiene dos trabajos con el mismo esquema de datos (ventas por región, vendedor y categoría): el caso de clase **DataDrive Logistics** y el homework **TechStore360**. En los dos, un único archivo de Power BI cambia de año y de umbral con parámetros, y muestra datos distintos según quién lo abre.

**Cómo abrirlos en otra PC:** los archivos leen los CSV desde la carpeta indicada en el parámetro **CarpetaDatos**. Al abrir el `.pbix` en otra computadora: Inicio → Transformar datos → Editar parámetros → cambiar CarpetaDatos por la carpeta donde están los CSV (terminada en `\`) → Aplicar cambios.

## 1. DataDrive Logistics (caso de clase)

**Datos:** `dd_sales_2024.csv` (350 ventas), `dd_sales_2025.csv` (260 ventas, hasta el 9/9), `dd_users.csv` (13 usuarios), `dd_regions.csv` (4 regiones).

**Parámetros (Power Query):**

| Parámetro | Tipo | Valores | Qué controla |
|---|---|---|---|
| CarpetaDatos | Texto | Ruta de la carpeta | Dónde están los CSV |
| ArchivoVentas | Texto | dd_sales_2024.csv · dd_sales_2025.csv | Qué año se carga |
| MinAmount | Número decimal | 0 · 100 · 250 · 500 · 1000 | Umbral mínimo de venta (what-if) |

**Modelo:** Regions (1) → Sales (*). Users queda sin relaciones: Power BI relacionó Users con Regions, pero la directora tiene región "Todas", que no existe en Regions, y eso generaba un valor vacío en los filtros. Las reglas consultan Users por email, así que la relación no hace falta.

**Roles:**

| Rol | Tabla | Regla DAX |
|---|---|---|
| Director General | — | Sin filtro |
| Gerente Regional | Regions | `[region] = LOOKUPVALUE(Users[region], Users[email], USERPRINCIPALNAME())` |
| Vendedor | Sales | `[seller_email] = USERPRINCIPALNAME()` |

**Pruebas** (2025, MinAmount 100; Modelado → Ver como):

| Usuario | Rol | Resultado |
|---|---|---|
| Sin rol | — | $170.070 · 258 órdenes · margen 22,4 % |
| gerente_sur@datadrive.com | Gerente Regional | Solo Sur: $43.838 · 68 órdenes |
| tomás.pérez@datadrive.com | Vendedor | $28.575 · 44 órdenes |

![DataDrive](datadrive_01_dashboard_2025.png)

## 2. TechStore360 (homework)

**Datos:** `techstore_sales.csv`, 500 ventas en un solo archivo: 2024 (312 ventas, $793.480,75) y 2025 (188 ventas, $477.469,69, hasta el 31/8). Sin vacíos ni duplicados; 5 ventas con profit negativo (dato real, no error). Los 64 vendedores venden en varias zonas.

**Tabla de usuarios** (`techstore_users.csv`, creada para el trabajo porque el caso no la trae): 1 Director General, 4 Jefes de Zona (uno por región) y los 64 vendedores, con nombre, correo, rol y zona. El nombre de los vendedores sale de su correo.

**Parámetros (Power Query):**

| Parámetro | Tipo | Valores | Qué controla |
|---|---|---|---|
| CarpetaDatos | Texto | Ruta de la carpeta | Dónde están los CSV |
| AnioVentas | Número decimal | 2024 · 2025 | Qué año se carga (filtra el archivo único) |
| MinAmount | Número decimal | 0 · 250 · 500 · 1000 · 2000 | Umbral mínimo de venta (what-if) |

Como los dos años vienen en el mismo archivo, el parámetro de origen filtra por año (`Date.Year([order_date]) = AnioVentas`) en lugar de cambiar de archivo. La venta más chica es de $102,29, por eso la lista de MinAmount usa valores que sí cambian el resultado.

**Modelo:** Sales, Users y Regions (tomada como lista única de zonas del archivo de ventas). Regions (1) → Sales (*); Users sin relaciones. Medidas en una tabla aparte, `Medidas`, comentadas en el código DAX: VentasTotales, ProfitTotal, Margen, Ordenes y ColorMargen.

**Roles:** Director General (sin filtro) · Jefe de Zona (regla en Regions, igual que en DataDrive) · Vendedor (regla en Sales por correo).

**Pruebas** (2025, MinAmount 500):

| Usuario | Rol | Resultado |
|---|---|---|
| Sin rol | — | $474.171 · 178 órdenes · margen 24,5 % |
| jefe_sur@techstore360.com | Jefe de Zona | Solo Sur: $152.572 · 52 órdenes · 24,6 % |
| agustín.gonzález@techstore360.com | Vendedor | $18.597 · 4 órdenes · 21,9 % |
| Cambio de parámetro AnioVentas a 2024 | — | $785.695 · 285 órdenes (control en Python) |

**Dashboard:** filtros por zona y categoría; tarjetas de ventas, profit, margen y órdenes; barras por zona ("Sur y Este concentran el 60 % de las ventas"); matriz por vendedor ("ningún vendedor llega al 4 % del total"); línea de ventas por mes.

**Extra credit hecho:** semáforo de rentabilidad en la tarjeta de margen y en la matriz (margen menor al 20 % en rojo, desde 20 % en verde). Por ejemplo, Norte + Software queda en rojo (18,3 %).

![TechStore360](techstore_01_dashboard_2025.png)

![Jefe de Zona Sur](techstore_02_rls_jefe_sur.png)

## Archivos

| Archivo | Contenido |
|---|---|
| `M3_L5_datadrive_laroga.pbix` | Caso de clase |
| `M3_L5_techstore360_laroga.pbix` | Homework |
| `dd_*.csv`, `techstore_sales.csv`, `techstore_users.csv` | Datos |
| `datadrive_0*.png`, `techstore_0*.png` | Dashboards y pruebas de roles |

</div>

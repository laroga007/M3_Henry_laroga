# Lecture 1: data storytelling y dashboards

<div align="justify">

Dos dashboards en Power BI que cuentan una historia con datos: **EduMarket** (homework) y **ShopifyPro** (caso de la clase). En los dos se verificaron con los datos las afirmaciones del caso antes de armar el dashboard, y los títulos dicen la conclusión.

## EduMarket (homework)

**Datos:** `edumarket_usage_1.csv`, 400 usuarios de una plataforma de cursos (enero 2023 al 4/2/2024). **Audiencia:** Dirección general.

**Historia:** "Los ingresos crecen, pero cambió quién los genera".
- El negocio no está en baja: USD 129 por día en 2024 contra 116 a inicios de 2023.
- **Design** cayó 20 % en el cuarto trimestre de 2023, perdió el 58 % de sus usuarios Premium (12 → 5) y tiene la satisfacción más baja (2,68).
- **Data** creció 57 %, pero su satisfacción bajó a 2,33: el mismo patrón que precedió la caída de Design.

**Decisiones:**
- 2024 incluye solo 35 días: el gráfico de ingresos usa el **promedio por día** para compararlo con trimestres completos.
- Los usuarios Free registran USD 11.847 de ingresos (24 % del total): se señala como dato a revisar.
- Dos páginas (Resumen y Detalle Design), filtros por región y tipo de usuario, botones de navegación y de restablecer filtros (marcador).

![EduMarket](edumarket_01_resumen.png)

## ShopifyPro (caso de la clase)

**Datos:** `shopifypro_orders.csv`, 500 pedidos (2023 y 2024 hasta el 14/5).

**Las afirmaciones del caso no coinciden con los datos:**
- "Furniture genera altas ventas pero baja rentabilidad": Furniture es la categoría que **menos** vende.
- "West es la región más rentable": por margen total, la más rentable es **South** (21,1 %). West solo gana promediando márgenes por pedido, una métrica inflada por 48 pedidos con ganancia mayor que la venta.
- "Home Office en East creciendo": baja de $6.206 (2023 T1) a $2.887 (2024 T1).

**Historia:** "South es la región más rentable… ¿Vende menos, gana mejor?". La ventaja es de 1,4 puntos; sin los 48 pedidos con error, las cuatro regiones quedan entre 15 % y 17 %.

![ShopifyPro](shopifypro_01_resumen.png)

## Archivos

| Archivo | Contenido |
|---|---|
| `M3_L1_edumarket_laroga.pbix` · `edumarket_usage_1.csv` | Homework EduMarket |
| `edumarket_01_resumen.png` · `_02_filtro_europe.png` · `_03_detalle_design.png` | Capturas de EduMarket |
| `M3_L1_shopifypro_laroga.pbix` · `shopifypro_orders.csv` | Caso ShopifyPro |
| `shopifypro_01_resumen.png` · `_02_filtro_2024_technology_east.png` · `_03_seleccion_east.png` | Capturas de ShopifyPro |
| `edumarket_logo.png` · `shopifypro_logo.png` | Logos ficticios, hechos para los dashboards |

</div>

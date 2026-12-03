# Final – Introducción a la Ciencia de Datos: Adventure Works Cycles

Limpieza y análisis descriptivo de las ventas por internet de **AdventureWorksDW2022**, la base de datos de ejemplo de Microsoft para SQL Server.

## Estructura

```
final-ciencia-de-datos/
├── analisis_ventas_adventureworks.ipynb   # notebook con todo el proceso
├── datos/
│   ├── SL/                                # tablas extraídas de SQL Server, sin limpieza (entrada)
│   │   └── ventas.csv, clientes.csv, productos.csv, geografia.csv, ...
│   ├── imagenes/                          # fotos de los productos con más ingresos (sección 6.12)
│   └── CL/ventas_CL.csv                   # dataset limpio e integrado (salida del notebook)
├── reporte/
│   └── REPORTE_CORRECCIONES.csv           # valores corregidos por deducción: original, corregido y método
├── graficos/                              # gráficos en PNG (salida del notebook)
├── .env.example                           # plantilla de las credenciales de la base
├── requirements.txt
└── README.md
```

## Ejecución local

### Linux, macOS o WSL

1. Instalar dependencias (solo la primera vez):

   ```bash
   python3 -m venv .venv
   .venv/bin/pip install -r requirements.txt
   ```

2. *(Opcional)* Para volver a extraer los datos desde SQL Server, restaurar `AdventureWorksDW2022.bak` en SQL Server 2022, copiar `.env.example` como `.env` y completar el usuario y la contraseña. El servidor debe tener habilitados TCP/IP (puerto 1433) y la autenticación de SQL Server. Sin `.env`, el notebook usa los CSV de `datos/SL/`.

   Con conexión, la sección 4.4 además migra el dataset limpio a una base nueva, `AdventureWorksLimpio` (ver [Migración y consultas SQL](#migración-y-consultas-sql)). El usuario necesita permiso para crear bases de datos.

3. Abrir el notebook:

   ```bash
   .venv/bin/jupyter notebook analisis_ventas_adventureworks.ipynb
   ```

   Este comando solo abre el notebook en el navegador; no ejecuta nada. Si el navegador no se abre solo (pasa en WSL), copiar la URL con `token=` que aparece en la terminal. Luego ejecutar todas las celdas en orden con **Run → Run All Cells**; los gráficos se guardan en `graficos/` al llegar a la sección 6.

   También se puede abrir en VS Code eligiendo el intérprete de `.venv`.

4. *(Alternativa)* Ejecutar el notebook completo desde la terminal, sin abrirlo. Es lo mismo que *Run All*: ejecuta todas las celdas en orden, genera los archivos de salida y guarda los resultados de cada celda dentro del mismo `.ipynb`:

   ```bash
   .venv/bin/jupyter nbconvert --to notebook --execute --inplace analisis_ventas_adventureworks.ipynb --ExecutePreprocessor.timeout=600
   ```

### Windows

Los mismos pasos, cambiando `.venv/bin/` por `.venv\Scripts\` y `python3` por `python`:

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\jupyter notebook analisis_ventas_adventureworks.ipynb
.venv\Scripts\jupyter nbconvert --to notebook --execute --inplace analisis_ventas_adventureworks.ipynb --ExecutePreprocessor.timeout=600
```

## Ejecución en Google Colab

1. Subir `analisis_ventas_adventureworks.ipynb` a Colab.
2. Ejecutar todas las celdas. La celda de la sección 2.2 pide subir los `.csv` de `datos/SL/` y las imágenes `.gif` de `datos/imagenes/`.
3. Las salidas (`datos/CL`, `reporte`, `graficos`) se crean en el panel de archivos de Colab.

## Migración y consultas SQL

La sección 4.4 del notebook migra el dataset limpio (`datos/CL/ventas_CL.csv`) a una **base nueva en SQL Server, `AdventureWorksLimpio`**, que tiene **solo datos limpios**. La base de origen `AdventureWorksDW2022` no se modifica.

```
AdventureWorksDW2022 (origen, sin limpiar) → datos/SL → limpieza en pandas → datos/CL → AdventureWorksLimpio (limpia)
```

El CSV de CL es una sola tabla ancha; en la base, los datos se separan en 7 tablas relacionadas para que cada cliente, producto o país se guarde una sola vez:

| Tabla | Clave primaria | Claves foráneas | Una fila por |
|---|---|---|---|
| `paises` | `pais` | — | País, con su región de venta |
| `geografia` | `id_geografia` | `pais` → `paises` | Ciudad y código postal |
| `clientes` | `id_cliente` | `id_geografia` → `geografia` | Cliente |
| `productos` | `id_producto` | — | Producto |
| `promociones` | `id_promocion` | — | Promoción |
| `ventas` | `pedido` + `linea` | `id_cliente`, `id_producto`, `id_promocion` | Línea de pedido |
| `razones_venta` | `pedido` + `linea` + `razon` | `pedido` + `linea` → `ventas` | Razón de compra declarada |

El diagrama entidad-relación está en la sección 4.4 del notebook. En SSMS también se puede generar en *AdventureWorksLimpio → Database Diagrams → New Database Diagram*, agregando las 7 tablas.

### Consultas de cada gráfico

Cada consulta reproduce sobre `AdventureWorksLimpio` el resultado de un gráfico de la sección 6. Cada una empieza con `USE AdventureWorksLimpio;`, que indica a SQL Server en qué base buscar las tablas; así funciona aunque en SSMS esté seleccionada otra base. Debajo de cada una está el resultado que devuelve. Los segmentos (6.11) pueden variar en décimas respecto del notebook, porque SQL Server y pandas reparten distinto a los clientes con el mismo gasto.

#### 6.1 Ingresos y margen por categoría

**Conclusión:** Bicicletas genera el 96,5 % de los ingresos. Accesorios tiene el mejor margen (62,6 %), pero aporta solo el 2,4 %.

```sql
USE AdventureWorksLimpio;

SELECT p.categoria,
       SUM(v.venta) AS ingresos,
       CAST(100.0 * SUM(v.venta) / SUM(SUM(v.venta)) OVER () AS DECIMAL(5, 1)) AS participacion_pct,
       CAST(100.0 * SUM(v.venta - v.costo) / SUM(v.venta) AS DECIMAL(5, 1)) AS margen_pct
FROM ventas v
JOIN productos p ON p.id_producto = v.id_producto
GROUP BY p.categoria
ORDER BY ingresos DESC;
```

| categoria | ingresos | participacion_pct | margen_pct |
|---|---|---|---|
| Bicicletas | 28 318 145 | 96,5 | 40,6 |
| Accesorios | 700 760 | 2,4 | 62,6 |
| Ropa | 339 773 | 1,2 | 40,1 |

#### 6.2 Evolución de ingresos y pedidos (promedio mensual por semestre)

**Conclusión:** En 2012 los ingresos bajan aunque suben los pedidos de bicicletas. En 2013 aparecen los accesorios (1 255 a 1 640 pedidos al mes) y los pedidos de bicicletas pasan de unos 300 a casi 1 000 al mes. Las filas de 2010 y 2014 son meses parciales (3 y 28 días, y enero 2014 sin bicicletas): se incluyen, pero no indican una caída real.

```sql
USE AdventureWorksLimpio;

-- Todos los meses; diciembre 2010 y enero 2014 son parciales (ver dias_con_ventas)
WITH meses AS (
    SELECT YEAR(v.fecha_pedido) AS anio,
           (MONTH(v.fecha_pedido) + 5) / 6 AS semestre,
           MONTH(v.fecha_pedido) AS mes,
           COUNT(DISTINCT v.fecha_pedido) AS dias_con_ventas,
           SUM(v.venta) AS ingresos,
           COUNT(DISTINCT CASE WHEN p.categoria = 'Bicicletas' THEN v.pedido END) AS pedidos_bicicletas,
           COUNT(DISTINCT CASE WHEN p.categoria = 'Accesorios' THEN v.pedido END) AS pedidos_accesorios
    FROM ventas v
    JOIN productos p ON p.id_producto = v.id_producto
    GROUP BY YEAR(v.fecha_pedido), (MONTH(v.fecha_pedido) + 5) / 6, MONTH(v.fecha_pedido)
)
SELECT anio, semestre,
       COUNT(*) AS meses,
       SUM(dias_con_ventas) AS dias_con_ventas,
       CAST(AVG(ingresos) AS DECIMAL(12, 0)) AS ingresos_por_mes,
       AVG(pedidos_bicicletas) AS pedidos_bicicletas_por_mes,
       AVG(pedidos_accesorios) AS pedidos_accesorios_por_mes
FROM meses
GROUP BY anio, semestre
ORDER BY anio, semestre;
```

| anio | semestre | meses | dias_con_ventas | ingresos_por_mes | pedidos_bicicletas_por_mes | pedidos_accesorios_por_mes |
|---|---|---|---|---|---|---|
| 2010 | 2 | 1 | 3 | 43 421 | 14 | 0 |
| 2011 | 1 | 6 | 178 | 537 159 | 166 | 0 |
| 2011 | 2 | 6 | 184 | 642 096 | 202 | 0 |
| 2012 | 1 | 6 | 182 | 448 369 | 244 | 0 |
| 2012 | 2 | 6 | 184 | 525 378 | 300 | 9 |
| 2013 | 1 | 6 | 181 | 1 108 790 | 652 | 1 255 |
| 2013 | 2 | 6 | 184 | 1 616 468 | 965 | 1 640 |
| 2014 | 1 | 1 | 28 | 45 695 | 0 | 774 |

#### 6.3 Estacionalidad: ingresos por año y mes (miles de US$)

**Conclusión:** Junio es un pico en los tres años completos (2011 a 2013) y el último trimestre cierra más alto que el primero. 2010 y 2014 tienen un solo mes, y parcial.

```sql
USE AdventureWorksLimpio;

-- Todos los años; 2010 y 2014 solo tienen un mes, y parcial
SELECT anio, [1] AS ene, [2] AS feb, [3] AS mar, [4] AS abr, [5] AS may, [6] AS jun,
       [7] AS jul, [8] AS ago, [9] AS sep, [10] AS oct, [11] AS nov, [12] AS dic
FROM (
    SELECT YEAR(fecha_pedido) AS anio, MONTH(fecha_pedido) AS mes, CAST(venta / 1000 AS FLOAT) AS miles
    FROM ventas
) AS v
PIVOT (SUM(miles) FOR mes IN ([1], [2], [3], [4], [5], [6], [7], [8], [9], [10], [11], [12])) AS t
ORDER BY anio;
```

| anio | ene | feb | mar | abr | may | jun | jul | ago | sep | oct | nov | dic |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2010 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | 43 |
| 2011 | 470 | 466 | 485 | 502 | 562 | 738 | 597 | 615 | 603 | 708 | 661 | 669 |
| 2012 | 495 | 507 | 373 | 400 | 359 | 555 | 445 | 524 | 486 | 535 | 538 | 625 |
| 2013 | 858 | 771 | 1 050 | 1 046 | 1 285 | 1 643 | 1 372 | 1 551 | 1 447 | 1 673 | 1 781 | 1 874 |
| 2014 | 46 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL |

#### 6.4 Importe por pedido con y sin bicicleta

**Conclusión:** Hay dos grupos separados: pedidos sin bicicleta de hasta US$ 261 y pedidos con bicicleta desde US$ 540. La media general (US$ 1 061) y la mediana (US$ 595) caen en el hueco entre los dos, así que no describen un pedido típico.

```sql
USE AdventureWorksLimpio;

WITH pedidos AS (
    SELECT v.pedido,
           SUM(v.venta) AS venta_pedido,
           MAX(CASE WHEN p.categoria = 'Bicicletas' THEN 1 ELSE 0 END) AS con_bicicleta
    FROM ventas v
    JOIN productos p ON p.id_producto = v.id_producto
    GROUP BY v.pedido
),
grupos AS (
    SELECT CASE con_bicicleta WHEN 1 THEN 'Con bicicleta' ELSE 'Sin bicicleta' END AS tipo_pedido, venta_pedido
    FROM pedidos
    UNION ALL
    SELECT 'Todos', venta_pedido FROM pedidos
)
SELECT DISTINCT tipo_pedido,
       COUNT(*) OVER (PARTITION BY tipo_pedido) AS pedidos,
       MIN(venta_pedido) OVER (PARTITION BY tipo_pedido) AS minimo,
       MAX(venta_pedido) OVER (PARTITION BY tipo_pedido) AS maximo,
       CAST(AVG(venta_pedido) OVER (PARTITION BY tipo_pedido) AS DECIMAL(10, 2)) AS media,
       CAST(PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY venta_pedido) OVER (PARTITION BY tipo_pedido)
            AS DECIMAL(10, 2)) AS mediana
FROM grupos
ORDER BY tipo_pedido;
```

| tipo_pedido | pedidos | minimo | maximo | media | mediana |
|---|---|---|---|---|---|
| Con bicicleta | 15 205 | 539,99 | 3 578,27 | 1 889,26 | 2 071,42 |
| Sin bicicleta | 12 454 | 2,29 | 261,38 | 50,79 | 39,98 |
| Todos | 27 659 | 2,29 | 3 578,27 | 1 061,45 | 594,97 |

#### 6.4 Edad de los clientes (a la fecha de la última venta)

**Conclusión:** La mediana de edad es 42 años y la mitad de los clientes tiene entre 35 y 52.

```sql
USE AdventureWorksLimpio;

WITH edades AS (
    SELECT FLOOR(DATEDIFF(DAY, fecha_nacimiento, (SELECT MAX(fecha_pedido) FROM ventas)) / 365.25) AS edad
    FROM clientes
)
SELECT DISTINCT
       PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY edad) OVER () AS q1,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY edad) OVER () AS mediana,
       PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY edad) OVER () AS q3
FROM edades;
```

| q1 | mediana | q3 |
|---|---|---|
| 35 | 42 | 52 |

#### 6.5 Ingresos y gasto por cliente según el país

**Conclusión:** Australia ingresa casi lo mismo que Estados Unidos con menos de la mitad de clientes: US$ 2 523 por cliente frente a US$ 1 201.

```sql
USE AdventureWorksLimpio;

SELECT g.pais,
       COUNT(DISTINCT v.id_cliente) AS clientes,
       SUM(v.venta) AS ingresos,
       CAST(100.0 * SUM(v.venta) / SUM(SUM(v.venta)) OVER () AS DECIMAL(5, 1)) AS participacion_pct,
       CAST(SUM(v.venta) / COUNT(DISTINCT v.id_cliente) AS DECIMAL(10, 0)) AS ingreso_por_cliente
FROM ventas v
JOIN clientes c ON c.id_cliente = v.id_cliente
JOIN geografia g ON g.id_geografia = c.id_geografia
GROUP BY g.pais
ORDER BY ingresos DESC;
```

| pais | clientes | ingresos | participacion_pct | ingreso_por_cliente |
|---|---|---|---|---|
| Estados Unidos | 7 819 | 9 389 790 | 32,0 | 1 201 |
| Australia | 3 591 | 9 061 001 | 30,9 | 2 523 |
| Reino Unido | 1 913 | 3 391 712 | 11,6 | 1 773 |
| Alemania | 1 780 | 2 894 312 | 9,9 | 1 626 |
| Francia | 1 810 | 2 644 018 | 9,0 | 1 461 |
| Canadá | 1 571 | 1 977 845 | 6,7 | 1 259 |

#### 6.6 Gasto del cliente típico (mediana) y % que compró bicicleta, por país

**Conclusión:** El cliente típico de Australia gasta US$ 1 938; el de Estados Unidos, US$ 124. La diferencia es la compra de bicicletas: 60 % en Australia frente a 42-46 % en Estados Unidos, Francia y Canadá.

```sql
USE AdventureWorksLimpio;

WITH por_cliente AS (
    SELECT v.id_cliente,
           g.pais,
           SUM(v.venta) AS gasto_total,
           MAX(CASE WHEN p.categoria = 'Bicicletas' THEN 1 ELSE 0 END) AS compro_bicicleta
    FROM ventas v
    JOIN productos p ON p.id_producto = v.id_producto
    JOIN clientes c ON c.id_cliente = v.id_cliente
    JOIN geografia g ON g.id_geografia = c.id_geografia
    GROUP BY v.id_cliente, g.pais
)
SELECT DISTINCT pais,
       CAST(PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY gasto_total) OVER (PARTITION BY pais) AS DECIMAL(10, 0))
           AS gasto_mediano,
       CAST(100.0 * AVG(1.0 * compro_bicicleta) OVER (PARTITION BY pais) AS DECIMAL(5, 1)) AS compro_bicicleta_pct
FROM por_cliente
ORDER BY gasto_mediano DESC;
```

| pais | gasto_mediano | compro_bicicleta_pct |
|---|---|---|
| Australia | 1 938 | 60,0 |
| Reino Unido | 565 | 53,9 |
| Alemania | 540 | 50,8 |
| Canadá | 233 | 41,8 |
| Estados Unidos | 124 | 45,6 |
| Francia | 98 | 45,1 |

#### 6.7 Los 10 modelos con más ingresos: precio y unidades

**Conclusión:** Mountain-200 es el modelo con más ingresos; los 10 primeros son todos bicicletas.

```sql
USE AdventureWorksLimpio;

SELECT DISTINCT TOP 10
       p.modelo,
       p.categoria,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY v.precio_unitario) OVER (PARTITION BY p.modelo) AS precio_mediano,
       SUM(v.cantidad) OVER (PARTITION BY p.modelo) AS unidades,
       SUM(v.venta) OVER (PARTITION BY p.modelo) AS ingresos
FROM ventas v
JOIN productos p ON p.id_producto = v.id_producto
ORDER BY ingresos DESC;
```

| modelo | categoria | precio_mediano | unidades | ingresos |
|---|---|---|---|---|
| Mountain-200 | Bicicletas | 2 294,99 | 3 552 | 7 929 475 |
| Road-150 | Bicicletas | 3 578,27 | 1 551 | 5 549 897 |
| Road-250 | Bicicletas | 2 443,35 | 1 903 | 4 451 260 |
| Touring-1000 | Bicicletas | 2 384,07 | 1 255 | 2 992 008 |
| Road-350-W | Bicicletas | 1 700,99 | 929 | 1 580 220 |
| Road-550-W | Bicicletas | 1 120,49 | 1 390 | 1 514 622 |
| Mountain-100 | Bicicletas | 3 374,99 | 396 | 1 341 121 |
| Road-750 | Bicicletas | 539,99 | 1 443 | 779 206 |
| Road-650 | Bicicletas | 782,99 | 852 | 645 380 |
| Touring-2000 | Bicicletas | 1 214,85 | 372 | 451 924 |

#### 6.7 Hueco de precios en el catálogo: modelos por rango de precio

**Conclusión:** Entre US$ 100 y US$ 500 solo hay dos accesorios (US$ 120 y US$ 159), y entre US$ 159 y US$ 540 no hay ningún producto: es un hueco en el catálogo.

```sql
USE AdventureWorksLimpio;

WITH modelos AS (
    SELECT DISTINCT p.modelo,
           PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY v.precio_unitario) OVER (PARTITION BY p.modelo) AS precio
    FROM ventas v
    JOIN productos p ON p.id_producto = v.id_producto
)
SELECT CASE WHEN precio < 100 THEN '1. Menos de US$ 100'
            WHEN precio <= 500 THEN '2. De US$ 100 a 500'
            ELSE '3. Más de US$ 500' END AS rango_precio,
       COUNT(*) AS modelos
FROM modelos
GROUP BY CASE WHEN precio < 100 THEN '1. Menos de US$ 100'
              WHEN precio <= 500 THEN '2. De US$ 100 a 500'
              ELSE '3. Más de US$ 500' END
ORDER BY rango_precio;
```

| rango_precio | modelos |
|---|---|
| 1. Menos de US$ 100 | 25 |
| 2. De US$ 100 a 500 | 2 |
| 3. Más de US$ 500 | 13 |

#### 6.8 Correlaciones

El gráfico 6.8 usa la correlación de Spearman, que SQL Server no calcula; está solo en el notebook.

#### 6.9 % de clientes que compró bicicleta según los autos que tiene

**Conclusión:** El 63 % de los clientes sin auto compró una bicicleta, frente al 37 % de los que tienen 4.

```sql
USE AdventureWorksLimpio;

WITH por_cliente AS (
    SELECT c.id_cliente, c.autos,
           MAX(CASE WHEN p.categoria = 'Bicicletas' THEN 1 ELSE 0 END) AS compro_bicicleta
    FROM clientes c
    JOIN ventas v ON v.id_cliente = c.id_cliente
    JOIN productos p ON p.id_producto = v.id_producto
    GROUP BY c.id_cliente, c.autos
)
SELECT autos,
       COUNT(*) AS clientes,
       CAST(100.0 * AVG(1.0 * compro_bicicleta) AS DECIMAL(5, 1)) AS compro_bicicleta_pct
FROM por_cliente
GROUP BY autos
ORDER BY autos;
```

| autos | clientes | compro_bicicleta_pct |
|---|---|---|
| 0 | 4 238 | 63,4 |
| 1 | 4 883 | 55,2 |
| 2 | 6 457 | 40,1 |
| 3 | 1 645 | 42,2 |
| 4 | 1 261 | 37,0 |

#### 6.9 % que compró bicicleta según autos (filas) e hijos (columnas)

**Conclusión:** Los porcentajes más altos están en los clientes con 0 autos y los más bajos en las familias con muchos autos e hijos. Las celdas con pocos clientes deben leerse con cuidado.

```sql
USE AdventureWorksLimpio;

WITH por_cliente AS (
    SELECT c.id_cliente, c.autos, c.hijos,
           MAX(CASE WHEN p.categoria = 'Bicicletas' THEN 100.0 ELSE 0 END) AS compro_bicicleta
    FROM clientes c
    JOIN ventas v ON v.id_cliente = c.id_cliente
    JOIN productos p ON p.id_producto = v.id_producto
    GROUP BY c.id_cliente, c.autos, c.hijos
)
SELECT autos,
       CAST([0] AS DECIMAL(4, 0)) AS hijos_0, CAST([1] AS DECIMAL(4, 0)) AS hijos_1,
       CAST([2] AS DECIMAL(4, 0)) AS hijos_2, CAST([3] AS DECIMAL(4, 0)) AS hijos_3,
       CAST([4] AS DECIMAL(4, 0)) AS hijos_4, CAST([5] AS DECIMAL(4, 0)) AS hijos_5
FROM (SELECT autos, hijos, compro_bicicleta FROM por_cliente) AS v
PIVOT (AVG(compro_bicicleta) FOR hijos IN ([0], [1], [2], [3], [4], [5])) AS t
ORDER BY autos;
```

| autos | hijos_0 | hijos_1 | hijos_2 | hijos_3 | hijos_4 | hijos_5 |
|---|---|---|---|---|---|---|
| 0 | 77 | 56 | 69 | 78 | 42 | 52 |
| 1 | 48 | 68 | 59 | 49 | 33 | 31 |
| 2 | 39 | 48 | 44 | 40 | 39 | 31 |
| 3 | 52 | 62 | 40 | 54 | 36 | 30 |
| 4 | 55 | 38 | 35 | 31 | 33 | 26 |

#### 6.10 Razones de compra declaradas (% de las líneas con alguna razón)

**Conclusión:** El precio aparece en el 88 % de las líneas, la promoción en el 14 % y la publicidad en TV solo en el 1 %.

```sql
USE AdventureWorksLimpio;

SELECT razon,
       COUNT(*) AS lineas,
       CAST(100.0 * COUNT(*) / (SELECT COUNT(*)
                                FROM (SELECT DISTINCT pedido, linea FROM razones_venta) AS x)
            AS DECIMAL(5, 1)) AS pct_lineas
FROM razones_venta
GROUP BY razon
ORDER BY lineas DESC;
```

| razon | lineas | pct_lineas |
|---|---|---|
| precio | 47 733 | 88,4 |
| promocion | 7 390 | 13,7 |
| otra | 3 653 | 6,8 |
| fabricante | 1 818 | 3,4 |
| resenas | 1 640 | 3,0 |
| calidad | 1 551 | 2,9 |
| publicidad_tv | 730 | 1,4 |

#### 6.11 Aporte de cada segmento de clientes (cuartiles de gasto total)

**Conclusión:** Los segmentos Alto y Premium (la mitad de los clientes) generan el 98 % de los ingresos. Ningún cliente Bajo o Medio compró una bicicleta y el 93 % de los Premium volvió a comprar.

```sql
USE AdventureWorksLimpio;

WITH por_cliente AS (
    SELECT v.id_cliente,
           SUM(v.venta) AS gasto_total,
           COUNT(DISTINCT v.pedido) AS pedidos,
           MAX(CASE WHEN p.categoria = 'Bicicletas' THEN 1 ELSE 0 END) AS compro_bicicleta
    FROM ventas v
    JOIN productos p ON p.id_producto = v.id_producto
    GROUP BY v.id_cliente
),
segmentados AS (
    SELECT *, NTILE(4) OVER (ORDER BY gasto_total, id_cliente) AS cuartil
    FROM por_cliente
)
SELECT CHOOSE(cuartil, 'Bajo', 'Medio', 'Alto', 'Premium') AS segmento,
       COUNT(*) AS clientes,
       CAST(100.0 * SUM(gasto_total) / SUM(SUM(gasto_total)) OVER () AS DECIMAL(5, 1)) AS ingresos_pct,
       CAST(100.0 * AVG(1.0 * compro_bicicleta) AS DECIMAL(5, 1)) AS compro_bicicleta_pct,
       CAST(100.0 * AVG(CASE WHEN pedidos > 1 THEN 1.0 ELSE 0 END) AS DECIMAL(5, 1)) AS recurrentes_pct
FROM segmentados
GROUP BY cuartil
ORDER BY cuartil;
```

| segmento | clientes | ingresos_pct | compro_bicicleta_pct | recurrentes_pct |
|---|---|---|---|---|
| Bajo | 4 621 | 0,4 | 0,0 | 4,4 |
| Medio | 4 621 | 1,5 | 0,0 | 33,5 |
| Alto | 4 621 | 22,5 | 97,6 | 17,4 |
| Premium | 4 621 | 75,6 | 100,0 | 93,3 |

#### 6.12 Producto con más ingresos de cada categoría

**Conclusión:** La Montaña-200 negra 46 es el producto con más ingresos (US$ 1,37 M). En accesorios lidera el casco deportivo Sport-100 rojo y en ropa, el short de montaña de mujer talla L.

```sql
USE AdventureWorksLimpio;

WITH por_producto AS (
    SELECT p.categoria, p.id_producto, p.producto, SUM(v.venta) AS ingresos,
           ROW_NUMBER() OVER (PARTITION BY p.categoria ORDER BY SUM(v.venta) DESC) AS puesto
    FROM ventas v
    JOIN productos p ON p.id_producto = v.id_producto
    GROUP BY p.categoria, p.id_producto, p.producto
)
SELECT categoria, id_producto, producto, ingresos
FROM por_producto
WHERE puesto = 1
ORDER BY ingresos DESC;
```

| categoria | id_producto | producto | ingresos |
|---|---|---|---|
| Bicicletas | BK-M68B-46 | Montaña: 200, negra, 46 | 1 373 470 |
| Accesorios | HL-U509-R | Casco deportivo: 100, rojo | 78 028 |
| Ropa | SH-W890-L | Women's Mountain Shorts, L | 25 406 |

# Modelo semántico: dimensiones, calendario, relaciones y medidas

**Parte de:** `Turismo_Internacional_Espana_v07.pbix` en adelante (actualizado hasta `v09`). Parte de las 7 tablas de hechos ya limpias e integradas (ver `INTEGRACION_V07.md`).

**Qué recoge:** cómo se unen las tablas (modelo en constelación con dos tablas de dimensión por eje), el calendario, las relaciones, las comprobaciones y las medidas DAX.

## 1. El diseño

Los hechos llegan con **distinta granularidad**, así que cada eje del análisis tiene dos niveles y cada hecho se relaciona con el nivel que tiene:

```
GEOGRAFÍA   Dim_Region (7) ──1:*── Dim_CCAA (19)
               │                      │
               ├── ① Gasto CCAA        └── ⑥ Ocupación CCAA
               ├── ④ Pernoctaciones
               └── ⑤ Viajeros

ORIGEN      Dim_Mercado (7) ──1:*── Dim_Pais (32)
               │                      │
               ├── ① Gasto CCAA        ├── ④ Pernoctaciones
               └── ② Gasto país        ├── ⑤ Viajeros
                                       └── ⑦ Ocupación país

TIEMPO      Calendario ──1:*── las 7 tablas de hechos

```

Al filtrar un valor del nivel superior (por ejemplo, "Alemania" en `Dim_Mercado`), el filtro llega a los hechos de su nivel directamente y a los del nivel inferior a través de la otra dimensión.

## 2. Dimensiones compartidas

Los hechos llegan con **distinta granularidad**: el gasto, por región EGATUR y mercado; la ocupación, por comunidad o por país. Por eso cada dimensión tiene **dos niveles**, y cada hecho se relaciona con el nivel que tiene.

| Dimensión | Cómo se crea en Power Query | Filas | Se relaciona con | 
| ----- | ----- | ----- | ----- | 
| `Dim_Region` | Referencia de `Dim_CCAA` → solo `Region_EGATUR` → Quitar duplicados | 7 | ①, ④, ⑤ y `Dim_CCAA` | 
| `Dim_CCAA` | (de la ⑥, ver su documento) | 19 | ⑥ | 
| `Dim_Mercado` | Referencia de `Dim_Pais` → solo `Mercado_EGATUR` → Quitar duplicados | 7 | ①, ② y `Dim_Pais` | 
| `Dim_Pais` | Referencia de `map_origen` → quitar `Tipo = Agregado` → `Pais_estandar` + `Mercado_EGATUR` → Quitar duplicados | 32 | ④, ⑤ y ⑦ | 

* **Receta del Tema 5 para normalizar:** *Referencia › Elegir columnas › Quitar duplicados.*

* **Las dimensiones se sacan de las tablas auxiliares, no de un hecho.** Así contienen los valores de **todas** las tablas. Por ejemplo, `Dim_Pais` tiene los 24 países de la ④⑤ y los 27 de la ⑦.

* **Comprobación de clave:** en `Dim_Pais`, `Pais_estandar` tiene 32 valores distintos y 32 únicos. No hay duplicados, así que la relación será 1 → \*, no de varios a varios.

* `Dim_Mercado` tiene 7 valores: los 5 mercados de EGATUR, *Resto del Mundo* y *Residentes en España*. Este último solo aparece en la ⑦, porque EGATUR no mide a los residentes.

## 3. Calendario

**Antes:** *Archivo → Opciones → Archivo actual → Carga de datos* → desmarcada **"Fecha y hora automáticas"**, para evitar una tabla de fechas oculta por cada columna de fecha.

```
Calendario =
ADDCOLUMNS(
    CALENDAR(DATE(2016, 1, 1), DATE(2025, 12, 31)),
    "Año", YEAR([Date]),
    "MesNum", MONTH([Date]),
    "Mes", FORMAT([Date], "mmmm"),
    "Trimestre", "T" & QUARTER([Date]),
    "AñoMes", FORMAT([Date], "yyyy-mm")
)

```

* **Marcada como tabla de fechas** (columna `Date`), y `Mes` ordenado por `MesNum`.

* **3.653 filas.** Es diaria aunque los datos son mensuales, porque Power BI solo permite marcar como tabla de fechas una tabla **sin días intermedios vacíos**. Los hechos usan el día 1 de cada mes y relacionan sin problema.

* **La ① es anual:** se le añadió `Fecha = #date([Año], 1, 1)`. Filtrando por año funciona normal. Filtrando por mes, la ① solo aparece en enero, lo cual es correcto, porque EGATUR por CCAA no se publica por meses.

## 4. Relaciones ✅

**18 relaciones**, todas **varios a uno (\* → 1)**, con **dirección única** y **activas**.

| Desde (\*) | Hasta (1) | Estado | 
| ----- | ----- | ----- | 
| `Fact_Gasto_CCAA[Region_EGATUR]` | `Dim_Region[Region_EGATUR]` | ✅ | 
| `Fact_Pernoctaciones_EGATUR[Region_EGATUR]` | `Dim_Region[Region_EGATUR]` | ✅ | 
| `Fact_Viajeros_EGATUR[Region_EGATUR]` | `Dim_Region[Region_EGATUR]` | ✅ | 
| `Dim_CCAA[Region_EGATUR]` | `Dim_Region[Region_EGATUR]` | ✅ | 
| `Fact_Ocupacion_CCAA[CCAA]` | `Dim_CCAA[CCAA]` | ✅ | 
| `Fact_Gasto_CCAA[País de residencia]` | `Dim_Mercado[Mercado_EGATUR]` | ✅ | 
| `Fact_Gasto_Pais[País de residencia]` | `Dim_Mercado[Mercado_EGATUR]` | ✅ | 
| `Dim_Pais[Mercado_EGATUR]` | `Dim_Mercado[Mercado_EGATUR]` | ✅ | 
| `Fact_Pernoctaciones_EGATUR[Pais_estandar]` | `Dim_Pais[Pais_estandar]` | ✅ | 
| `Fact_Viajeros_EGATUR[Pais_estandar]` | `Dim_Pais[Pais_estandar]` | ✅ | 
| `Fact_Ocupacíon_Pais[Pais_estandar]` | `Dim_Pais[Pais_estandar]` | ✅ | 
| Las 7 tablas de hechos `[Fecha]` | `Calendario[Date]` | ✅ | 

### Una relación que sobraba: dos caminos hacia la ⑦

Power BI había creado también `Fact_Ocupacíon_Pais[Mercado_EGATUR]` → `Dim_Mercado`. Con ella había **dos caminos** de `Dim_Mercado` a la ⑦: uno directo y otro a través de `Dim_Pais`. Power BI no permite caminos ambiguos, así que dejó **inactiva** la relación `Dim_Pais` → `Dim_Mercado`.

* **Corrección:** se eliminó la relación directa y se activó `Dim_Pais` → `Dim_Mercado`.

* La columna `Mercado_EGATUR` de la ⑦ queda **oculta**: esa información ya llega desde `Dim_Pais`.

* **La lección:** una relación **inactiva** que no has pedido es una señal de que hay un camino doble en el modelo.

## 5. Comprobaciones del modelo ✅

Igual que en Kinesia: una página de prueba con un **segmentador** de `Calendario[Año]` y tablas que cruzan dimensiones y hechos. Sirve para comprobar que **los filtros viajan** y que **no aparece ninguna fila "(En blanco)"**.

### Tabla A · Geografía (2025) → `Dim_Region` + gasto ① + viajeros ⑤

| Región | Gasto total (M€) | 
| ----- | ----- | 
| 01 Andalucía | 20.032,82 | 
| 04 Balears, Illes | 21.059,73 | 
| 05 Canarias | 24.405,07 | 
| 09 Cataluña | 24.813,82 | 
| 10 Comunitat Valenciana | 16.032,76 | 
| 13 Madrid, Comunidad de | 17.938,05 | 
| Otras Comunidades Autónomas | 10.461,08 | 
| **Total** | **134.743,33** ✅ | 

### Tabla B · Origen (2025) → `Dim_Mercado` + gasto ② + viajeros ⑤ (a través de `Dim_Pais`)

| Mercado | Gasto total (M€) | Viajeros en hotel | 
| ----- | ----- | ----- | 
| Alemania | 15.873,37 | 7.557.808 | 
| Francia | 11.591,75 | 6.551.673 | 
| Italia | 5.451,93 | 3.468.996 | 
| Países Nórdicos | 8.276,95 | 2.396.332 | 
| Reino Unido | 23.666,16 | 11.794.019 | 
| Resto del Mundo | 69.883,18 | 26.440.555 | 
| **Total** | **134.743,34** ✅ | **58.209.383** | 

### Tabla C · Tiempo → `Calendario[Año]` + visitantes ③

2025: **144.037.700 visitantes** ✅

### Lo que validan

* **Validación cruzada del gasto:** la ① (por región) y la ② (por mercado) son tablas distintas del INE y suman lo mismo, tanto en 2025 (134.743 M€) como en todo el periodo 2016–2025 (**857.586 M€**). La diferencia de céntimos se debe al redondeo de cada tabla.

* **El camino de dos saltos funciona:** los viajeros de la ⑤ llegan a `Dim_Mercado` a través de `Dim_Pais`, y el total es el mismo en la tabla A y en la B (58.209.383).

* **Ninguna fila "(En blanco)"**, después de la corrección de abajo.

### Error encontrado: `Países africanos` frente a `África`

* **Síntoma:** en la tabla B aparecía una fila **sin nombre de mercado** con **976.870 viajeros**.

* **Causa:** en la ④ y la ⑤, el INE llama al grupo `Países africanos`, pero en `Dim_Pais` (desde `map_origen`) se llama `África`. Al no encontrar su pareja en la dimensión, esos viajeros caían en "(En blanco)".

* **Corrección:** en `Fact_Viajeros_EGATUR` y `Fact_Pernoctaciones_EGATUR`, paso final **Reemplazar valores** en `Pais_estandar`: `Países africanos` → `África`, con "toda la celda" marcado.

* **La lección:** una clave sin pareja **no da error**: da una fila "(En blanco)". Es la regla de "sin huérfanos" del Tema 4.

## 6. Medidas DAX ✅

Todas las medidas se han centralizado en una tabla dedicada **`_Medidas`** (creada mediante *Especificar datos* / *Crear tabla* y eliminando su columna vacía inicial para convertirla en tabla exclusiva de medidas).

### Fórmulas implementadas (base y KPI)

| Categoría | Medida | Fórmula DAX | Formato | 
| ----- | ----- | ----- | ----- | 
| **Base** | `Gasto total` | `SUM(Fact_Gasto_CCAA[Gasto total])` | Decimal (`0,00`) | 
| **Base** | `Turistas` | `SUM(Fact_Gasto_CCAA[Turistas])` | Entero (`#,##0`) | 
| **KPI 1** | `% Cuota de gasto` | `DIVIDE([Gasto total], CALCULATE([Gasto total], ALL(Dim_Mercado)))` | Porcentaje (`0,00 %`) | 
| **KPI 2** | `% Cuota de turistas` | `DIVIDE([Turistas], CALCULATE([Turistas], ALL(Dim_Mercado)))` | Porcentaje (`0,00 %`) | 
| **KPI 3** | `Brecha de valor (p.p.)` | `([% Cuota de gasto] - [% Cuota de turistas]) * 100` | Decimal (`0,00`) | 
| **Auxiliar** | `Gasto año anterior` | `CALCULATE([Gasto total], SAMEPERIODLASTYEAR(Calendario[Date]))` | Decimal (`0,00`) | 
| **KPI 4** | `% Var. interanual gasto` | `DIVIDE([Gasto total] - [Gasto año anterior], [Gasto año anterior])` | Porcentaje (`0,00 %`) | 

### Comprobación de totales de las medidas DAX (Año = 2025) ✅

| Medida | Total obtenido en 2025 | Validación | 
| ----- | ----- | ----- | 
| **`Gasto total`** | **`134.743,33`** M€ | Coincide exactamente con la Tabla A de comprobación ✅ | 
| **`Turistas`** | **`96.798.902`** turistas | Volumen anual EGATUR 2025 verificado ✅ | 
| **`% Cuota de gasto`** | **`100,00 %`** | El denominador con `ALL(Dim_Mercado)` suma correctamente el total ✅ | 
| **`% Cuota de turistas`** | **`100,00 %`** | El denominador con `ALL(Dim_Mercado)` suma correctamente el total ✅ | 
| **`Brecha de valor (p.p.)`** | **`0,00`** p.p. | En el total global ambas cuotas son 100 %, por lo que la diferencia es 0,00 ✅ | 
| **`Gasto año anterior`** | **`126.143,23`** M€ | Recupera correctamente el gasto total cerrado de **2024** mediante `SAMEPERIODLASTYEAR` ✅ | 
| **`% Var. interanual gasto`** | **`6,82 %`** | Crecimiento interanual exacto de 2025 frente a 2024: `(134.743,33 - 126.143,23) / 126.143,23` ✅ | 

## 7. Preguntas que nos puede hacer el profe

**¿Por qué hay dos dimensiones de geografía y dos de origen?**
Porque los datos llegan a niveles distintos. El gasto se publica por región EGATUR (6 comunidades + "Otras") y por mercado (5 + Resto). La ocupación, por comunidad y por país. Cada hecho se relaciona con su nivel, y el nivel superior filtra al inferior: al elegir "Alemania" en `Dim_Mercado`, el filtro llega al gasto directamente y a la ocupación a través de `Dim_Pais`.

**¿Por qué el calendario es diario si los datos son mensuales?**
Porque Power BI solo permite marcar como tabla de fechas una tabla continua, sin días que falten. Los hechos se guardan en el día 1 de cada mes y la relación funciona igual.

**¿Por qué la ⑦ no se relaciona directamente con `Dim_Mercado`, si tiene la columna `Mercado_EGATUR`?**
Porque ya llega a `Dim_Mercado` a través de `Dim_Pais`. Con las dos relaciones habría dos caminos para el mismo filtro y Power BI desactiva uno. Se deja un único camino: Mercado → País → hechos.

**¿Cómo sabéis que el modelo está bien unido?**
Con tablas de comprobación. El gasto por región (①) y el gasto por mercado (②) suman lo mismo, 134.743 M€ en 2025 y 857.586 M€ en 2016–2025, aunque son tablas distintas del INE. Además, no hay ninguna fila "(En blanco)". La única que apareció (976.870 viajeros de `Países africanos`) se corrigió unificando el nombre con `Dim_Pais`.

**¿Por qué las dimensiones salen de las tablas auxiliares y no de los hechos?**
Porque una dimensión sacada de un solo hecho solo tendría sus valores, y los países de otra tabla saldrían en "(En blanco)". Las auxiliares (`map_origen`, `dim_geografia`) reúnen los valores de todas las tablas.

**¿Cómo se interpreta la medida `Brecha de valor (p.p.)` y por qué da `0,00` en el total?**
Mide la diferencia en puntos porcentuales entre el peso de un mercado sobre el gasto total (`% Cuota de gasto`) y su peso sobre el volumen de turistas (`% Cuota de turistas`). Si un mercado tiene brecha positiva (por ejemplo, `+3,50 p.p.`), aporta más ingresos que volumen de visitantes (turismo de mayor gasto medio); si es negativa, aporta más volumen que gasto relativo. En la fila Total ambas cuotas suman `100,00 %`, por lo que su diferencia es exactamente `0,00`.
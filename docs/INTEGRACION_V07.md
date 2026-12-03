# Integración: de siete tablas sueltas a un solo .pbix (v07)

**Resultado:** `Turismo_Internacional_Espana_v07.pbix`, con las 7 tablas de hechos limpias en un único archivo y conectadas al repositorio nuevo. El modelo (dimensiones, calendario, relaciones y medidas) se documenta en `MODELO_SEMANTICO.md`.

**Por qué este documento:** cada tabla tiene su propio documento de limpieza. Este recoge lo que pasó **al juntarlas**: los errores que salieron al compararlas entre sí, y cómo se corrigieron.

---

## 1. Punto de partida

| Versión | Qué tenía | Problema |
|---|---|---|
| v05 | ①, ③, ④, ⑤, ⑦ y, con la carga habilitada, ⑥ + `Dim_CCAA` | Faltaba la ② |
| v06 | ① + la ② (`Gastos_Principal_2`, `Datos_Base`, `Tasa_Variación`) + `Calendario` | No partía de la v05: le faltaban ③, ④, ⑤, ⑥ y ⑦ |

**Decisión:** se toma la **v05 como base** y se le añade la ② copiando la consulta desde la v06 (Ctrl+C en el Editor de Power Query de la v06 → Ctrl+V en el de la v05). Al copiar una consulta se copia su receta en M, incluido el `Origen`, así que **sigue actualizándose** desde GitHub. El resultado se guarda como **v07**.

---

## 2. Comprobación tabla por tabla contra su punto de control

Antes de unir nada, cada tabla se comparó con el número de filas esperado en su documento de limpieza.

| Tabla | Esperado | Encontrado | Estado |
|---|---|---|---|
| ① `Fact_Gasto_CCAA` | 420 filas | 420 | ✅ |
| ③ `Fact_Visitantes_Frontera` | 240 filas | 240 | ✅ |
| ④ `Fact_Pernoctaciones_EGATUR` | 2.016 filas | 2.016 | ✅ (pero ver errores 3.2 y 3.3) |
| ⑤ `Fact_Viajeros_EGATUR` | 2.016 filas | **1.728** | ❌ → corregido (3.1) |
| ⑥ `Fact_Ocupacion_CCAA` · `Dim_CCAA` | 22.800 · 19 filas | pendiente · 19 | ⏳ |
| ⑦ `Fact_Ocupacíon_Pais` | 27 países × 120 meses = 3.240 | 3.240 | ✅ |

> **La lección:** el recuento de filas es la comprobación más barata y la que más errores destapa. Un error de una letra no da error en Power Query: da **cifras equivocadas**.

---

## 3. Errores encontrados al integrar y cómo se corrigieron

### 3.1 ⑤ Viajeros: Baleares desaparecía (errata "Ballears")

- **Síntoma:** 1.728 filas en lugar de 2.016. Como 1.728 = **6** regiones × 24 mercados × 12 meses, faltaba una región: `Balears, Illes`.
- **Causa:** en el paso `Crear columna Región_EGATUR` (columna condicional), la cláusula de Baleares buscaba la provincia **`Ballears, Illes`**, con dos L. El INE la escribe `Balears, Illes`. Ninguna fila cumplía la condición y, por la cláusula *"De lo contrario"*, **todo Baleares acababa sumado en "Resto"**.
- **Corrección:** valor de la cláusula corregido a `Balears, Illes`.
- **Comprobación:** 2.016 filas y 7 regiones.

### 3.2 ④ y ⑤: la región no se llamaba igual que en la ① y la ⑥

- **Síntoma:** la ① (EGATUR) y `Dim_CCAA` usan `01 Andalucía`, `04 Balears, Illes`… y `Otras Comunidades Autónomas`. La ④ y la ⑤ usaban `Andalucía`, `Balears, Illes`… y `Resto de CC. AA.`.
- **Riesgo:** al relacionarlas con una dimensión de regiones común, las filas de la ④ y la ⑤ no encontrarían pareja y saldrían en **"(En blanco)"**.
- **Corrección** (en las dos consultas, al final): 7 pasos de **Reemplazar valores** con *"Coincidir con el contenido de toda la celda"* marcado.

| Antes | Después |
|---|---|
| `Andalucía` | `01 Andalucía` |
| `Balears, Illes` | `04 Balears, Illes` |
| `Canarias` | `05 Canarias` |
| `Cataluña` | `09 Cataluña` |
| `Comunitat Valenciana` | `10 Comunitat Valenciana` |
| `Madrid, Comunidad de` | `13 Madrid, Comunidad de` |
| `Resto de CC. AA.` | `Otras Comunidades Autónomas` |

- Además, la columna se renombró de `Región_EGATUR` a **`Region_EGATUR`**, sin tilde, igual que en la ① y en `Dim_CCAA`, con tipo **Texto**. `Viajeros` y `Pernoctaciones` quedaron como **Número entero**.
- **¿Por qué "toda la celda"?** Si no, al reemplazar `Canarias` también se cambiaría la parte de un texto que ya dijera `05 Canarias`.
- **¿Por qué se toman los nombres de EGATUR?** Porque el gasto (①) es la tabla central de la pregunta de negocio. La ocupación se adapta al gasto, no al revés.

### 3.3 ④ Pernoctaciones: fechas en 2024 en lugar de 2025

- **Síntoma:** la columna `Fecha` iba de 01/01/2024 a 01/12/2024.
- **Causa:** el CSV del INE solo trae el nombre del mes (`Enero`…`Diciembre`), sin año. El año se añade a mano en el paso `Crear columna Fecha`, y en la ④ estaba escrito `2024`, mientras que en la ⑤ y en el documento de la tabla es `2025`.
- **Riesgo:** pernoctaciones y viajeros quedarían en años distintos del calendario y no se podrían cruzar (por ejemplo, para calcular la estancia media).
- **Corrección:** `Date.FromText("01/" & [Meses] & "/2025", "es-ES")`.

### 3.4 Enlaces al repositorio antiguo

- **Causa:** Marina perdió la cuenta de la universidad, que era la dueña del repositorio original. Todas las consultas apuntaban a `MarinaHerreraRamirez/Trabajo-Final-de-Visualizacion`.
- **Corrección:** en el paso `Origen` de las 9 consultas que leen de GitHub, se sustituyó `MarinaHerreraRamirez/Trabajo-Final-de-Visualizacion` por **`marinahramiirez-create/Proyecto-Final-Visualizacion`**. El resto de la URL no cambia.
- **Consultas con `Origen` propio:** `Gasto_Base` (①), `Gastos_Principal_2` (②), `Fact_Visitantes_Frontera` (③), `Fact_Pernoctaciones_EGATUR` (④), `Fact_Viajeros_EGATUR` (⑤), `Fact_Ocupacion_CCAA` (⑥), `Fact_Ocupacíon_Pais` (⑦), `dim_geografia` y `map_origen`.
- **Comprobación:** en *Inicio → Transformar datos → Configuración de origen de datos*, al buscar `marinahramii` aparecen las **9** entradas.

---

## 4. La tabla ② en el modelo: `Fact_Gasto_Pais`

La limpieza base es la de Marina (`Gastos_Principal_2`, ver `limpieza_modelado_gasto_turistas_tabla_2.md`). Al integrarla se hicieron tres cambios de diseño:

1. **No se trae `Tasa_Variación`.** Es la variación que ya publica calculada el INE. La variación interanual es uno de nuestros KPI y la calculamos nosotros con una **medida DAX**.
2. **No se trae su `Calendario`.** El modelo tiene un único calendario, común a las 7 tablas (ver `MODELO_SEMANTICO.md`).
3. **Las métricas pasan a columnas.** En `Datos_Base`, la columna `Total` mezclaba euros, euros por persona, euros por día y días. Si se suma sin filtrar, el resultado no tiene sentido. Ahora hay una columna por métrica, igual que en la ①.

### Pasos de `Fact_Gasto_Pais` (Referencia de `Gastos_Principal_2`)

| # | Paso | Qué hace | Por qué |
|---|---|---|---|
| 1 | Solo dato base y sin Total | `Tipo de dato` = Dato base · quita `Total` | Fuera tasas y acumulados. El Total es la suma de los 6 mercados: si se deja, se cuenta dos veces |
| 2 | Periodo 2016–2025 | Entre 01/01/2016 y 01/12/2025 | Mismo periodo de análisis que el resto del modelo |
| 3 | Quitar Tipo de dato | Elimina la columna | Ya solo tiene un valor |
| 4 | Métricas en columnas | **Columna dinámica** sobre `Gastos y duración media de los viajes`, valores `Total`, *No agregar* | Una columna por métrica (gasto total, gasto medio, gasto diario, duración) |
| 5 | Calcular Turistas | `if [Gasto medio por persona] = 0 then 0 else Number.Round([Gasto total] * 1000000 / [Gasto medio por persona], 0)` | Reconstruye los turistas igual que en la ① |
| 6 | Calcular Días | `Number.Round([Turistas] * [Duración media de los viajes], 0)` | Reconstruye las noches de estancia |
| 7 | Turistas y Días a entero | Tipo Número entero | Son recuentos |
| 8 | Nombres iguales al resto del modelo | `País_residencia` → `País de residencia` · `Periodo` → `Fecha` | Mismos nombres que en la ① |

`Gastos_Principal_2` queda **con la carga deshabilitada**: es la base, como `Gasto_Base` en la ①.

### Abril y mayo de 2020: por qué 0 y no nulo

Con las fronteras cerradas, el INE publica **0** en todas las métricas de esos dos meses. La división `0 / 0` daba *NaN* y, al convertir a entero, **error** (12 filas = 6 mercados × 2 meses). La condición `if … = 0 then 0` lo evita.

Aquí el 0 es **real**: no vino nadie, igual que en la FRONTUR ③. Es diferente de los huecos de la ⑦, donde el turista sí existió pero el INE no publicó el dato, y por eso allí se dejan en nulo.

### Comprobaciones

| Comprobación | Valor esperado | ✅ |
|---|---|---|
| Filas | 6 mercados × 120 meses = **720** | ✅ |
| Alemania, enero de 2016 | 469,04 M€ / 1.000 € = **469.040 turistas** · × 9,79 días = **4.591.902 días** | ✅ |
| Gasto total de 2025, suma de los 6 mercados | **134.743 M€** (Total del INE: 134.743,32) | |
| Turistas de 2025 | ≈ **96,8 millones**, cuadra con la FRONTUR ③ (96.803.893) | |
| Errores en Turistas y Días | 0 % | ✅ |

---

## 5. Preguntas que nos puede hacer el profe

**¿Cómo detectasteis los errores de la ④ y la ⑤?**
Comparando el número de filas de cada tabla con el punto de control de su documento. 1.728 en lugar de 2.016 indicaba que faltaba exactamente una región.

**¿Por qué una errata no dio error?**
Porque la columna condicional termina en *"De lo contrario → Otras"*. Una provincia mal escrita no falla: se va a "Otras" sin avisar. Por eso hay que validar los totales, no solo mirar que no haya errores.

**¿Por qué no usasteis la tasa de variación que publica el INE?**
Porque la variación interanual es uno de nuestros KPI y la calculamos con una medida DAX. Así funciona con cualquier filtro (mercado, región, periodo), y la tasa del INE solo vale para el total que publica.

**¿Qué pasa si el INE publica datos nuevos o cambia el repositorio?**
Se sustituye el CSV en GitHub manteniendo el nombre y se pulsa *Actualizar*. Si cambia el repositorio, como nos pasó, se cambia la ruta en el paso `Origen` de cada consulta.

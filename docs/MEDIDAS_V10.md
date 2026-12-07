# Medidas añadidas en la v10

**Parte de:** `Turismo_Internacional_Espana_v09.pbix` (modelo de Yuridia, ver `GUIA_MODELO_SEMANTICO_V07_a_V09.md`).
**Resultado:** `Turismo_Internacional_Espana_v10.pbix`.
**Qué recoge:** las medidas que faltaban para responder a la pregunta del proyecto (gasto por turista, estacionalidad y ocupación de extranjeros), sus comprobaciones y una limitación de los datos que hay que contar en la memoria.

Todas las medidas están en la tabla **`_Medidas`**. Ninguna suma medias: las medias se calculan siempre dividiendo dos totales con `DIVIDE`.

---

## 1. Medidas nuevas

### Gasto por turista (KPI central de la pregunta)

`Gasto total` está en **millones de euros**, por eso se multiplica por 1.000.000.

| Medida | Fórmula DAX | Formato |
|---|---|---|
| `Gasto por turista (€)` | `DIVIDE([Gasto total] * 1000000, [Turistas])` | Moneda (€) |
| `Días` | `SUM(Fact_Gasto_CCAA[Días])` | Entero |
| `Gasto diario (€)` | `DIVIDE([Gasto total] * 1000000, [Días])` | Moneda (€), 2 decimales |
| `Duración media (días)` | `DIVIDE([Días], [Turistas])` | Decimal, 2 decimales |

### Estacionalidad del gasto

La tabla ① es anual: filtrando por mes solo aparece en enero. Para ver los meses se usa la ②, que es mensual.

| Medida | Fórmula DAX | Formato |
|---|---|---|
| `Gasto mensual (M€)` | `SUM(Fact_Gasto_Pais[Gasto total])` | Decimal, 2 decimales |

### Ocupación de extranjeros

La ⑥ ya solo contiene *Residentes en el Extranjero*. La ⑦ incluye *Residentes en España*, que se excluye en la medida, porque EGATUR solo mide a los no residentes.

| Medida | Fórmula DAX | Formato |
|---|---|---|
| `Viajeros extranjeros` | `SUM(Fact_Ocupacion_CCAA[Viajeros])` | Entero |
| `Pernoctaciones extranjeros` | `SUM(Fact_Ocupacion_CCAA[Pernoctaciones])` | Entero |
| `Estancia media alojamiento (noches)` | `DIVIDE([Pernoctaciones extranjeros], [Viajeros extranjeros])` | Decimal, 2 decimales |
| `Viajeros hotel por país` | `CALCULATE(SUM('Fact_Ocupacíon_Pais'[Viajeros]), KEEPFILTERS('Fact_Ocupacíon_Pais'[Pais_estandar] <> "Residentes en España"))` | Entero |
| `Viajeros hotel por región` | `SUM(Fact_Viajeros_EGATUR[Viajeros])` | Entero |
| `Visitantes frontera` | `SUM(Fact_Visitantes_Frontera[Visitantes])` | Entero |

**Nota:** el nombre de la tabla ⑦ lleva una tilde (`Fact_Ocupacíon_Pais`). En DAX, un nombre con tildes o espacios va **entre comillas simples**. Si se renombra a `Fact_Ocupacion_Pais`, Power BI actualiza la fórmula sola.

**Medidas explícitas en la página de comprobación:** en las tablas de comprobación se han sustituido las columnas arrastradas ("Suma de Gasto total", "Suma de Viajeros", "Suma de Visitantes") por estas medidas.

---

## 2. Comprobaciones (año 2025)

| Medida | Valor | Cómo se comprobó |
|---|---|---|
| `Gasto por turista (€)` | **1.392 €** | 134.743,33 M€ / 96.798.902 turistas |
| `Gasto diario (€)` | **195,18 €** | 134.743,33 M€ / 690.337.706 días |
| `Duración media (días)` | **7,13** | 690.337.706 días / 96.798.902 turistas |
| `Gasto mensual (M€)` | **134.743,34** | Igual que la ① (134.743,33): diferencia de céntimos por redondeo |
| `Viajeros extranjeros` | **79.950.003** | Suma de la ⑥ |
| `Pernoctaciones extranjeros` | **328.754.326** | Suma de la ⑥ |
| `Estancia media alojamiento (noches)` | **4,11** | 328.754.326 / 79.950.003 |
| `Viajeros hotel por país` | **62.425.967** | Suma de la ⑦ sin residentes en España |
| `Viajeros hotel por región` | **58.209.383** | Suma de la ⑤ (ver la limitación del punto 4) |
| `Visitantes frontera` | **144.037.700** | Suma de la ③ |

Todos los valores se calcularon también fuera de Power BI, directamente desde los datos de la v09, y coinciden.

---

## 3. Primeros hallazgos (2025)

**Gasto por turista por región:** Madrid 1.965 € (el más alto, con de los menores volúmenes de turistas), Canarias 1.555 €, Andalucía 1.388 €, Baleares 1.340 €, C. Valenciana 1.292 €, Cataluña 1.238 €, Otras CCAA 1.116 €.

**Gasto por turista por mercado:** Resto del Mundo 1.661 €, Países Nórdicos 1.615 €, Alemania 1.317 €, Reino Unido 1.240 €, Italia 956 €, Francia 908 € (el más bajo).

**Brecha de valor:** Resto del Mundo aporta el 51,9 % del gasto con el 43,5 % de los turistas (+8,4 p.p.). Francia, al revés: 13,2 % de los turistas y 8,6 % del gasto (−4,6 p.p.).

**Estacionalidad:** el gasto de julio (16.433 M€) duplica al de enero (7.143 M€). Julio y agosto concentran el 24 % del gasto del año.

**Estancia:** 4,1 noches en alojamientos reglados frente a 7,1 días de viaje según EGATUR. Una parte importante de las noches se pasa fuera de hoteles, campings, apartamentos y alojamientos rurales (viviendas de uso turístico, casas de familiares o amigos). Por eso los viajeros de la EOH no sirven como denominador del gasto.

---

## 4. Limitación: la ⑤ suma menos viajeros que la ⑦

En 2025, `Viajeros hotel por región` (⑤) da **58.209.383** y `Viajeros hotel por país` (⑦) da **62.425.967**: **4,2 millones menos**. No es un error del modelo.

**Causa principal: las dos tablas del INE no desglosan los mismos grupos de países.**

| Grupo | ⑤ (por provincias) | ⑦ (por país) |
|---|---|---|
| Resto de la U.E. | no se publica | 1.893.116 |
| Resto del Mundo | no se publica | 3.557.709 |
| República China | 1.254.649 | no se publica |
| Resto de América / América (sin EEUU) | 4.916.123 | 4.916.267 |
| Resto de Europa sin U.E. / Otros Países Europeos | 2.012.865 | 2.013.354 |

La ⑤ no incluye a los viajeros de "Resto de la U.E." ni de "Resto del Mundo" (5,45 millones), y sí desglosa China (1,25 millones), que la ⑦ no tiene. 5,45 − 1,25 = 4,2 millones. Por eso casi toda la diferencia cae en el mercado **Resto del Mundo** (26,4 frente a 30,7 millones).

**Causa secundaria: el secreto estadístico.** En los mercados que están en las dos tablas la diferencia es mínima (Alemania 67 viajeros, Francia 3, Reino Unido 174): son las celdas de provincias pequeñas que el INE oculta con `..` o `.`.

**Cómo se usa cada una:**

* Para **viajeros por mercado o el total nacional**, la ⑦ (`Viajeros hotel por país`), que es la completa.
* La ⑤ solo para **repartir por región EGATUR**, sabiendo que deja fuera en torno al 7 % de los viajeros.

---

## 5. Preguntas que nos puede hacer el profe

**¿Por qué el gasto por turista se calcula con DIVIDE y no promediando la columna "Gasto medio por persona"?**
Porque la media de medias no es la media: cada mercado y región tiene un número de turistas distinto. Dividir el gasto total entre los turistas totales pondera bien.

**¿Por qué multiplicáis por 1.000.000?**
Porque `Gasto total` viene en millones de euros y queremos el gasto por turista en euros.

**¿Por qué hay dos medidas de gasto (`Gasto total` y `Gasto mensual`)?**
`Gasto total` usa la ① (anual, por región y mercado); `Gasto mensual` usa la ② (mensual, por mercado). Suman lo mismo, y la segunda permite ver la estacionalidad.

**¿Por qué los viajeros por región no coinciden con los viajeros por país?**
Porque el INE no publica los mismos grupos de países en las dos tablas (ver el punto 4).

**¿Por qué la estancia media en alojamientos es menor que la duración del viaje?**
Porque la EOH solo cuenta noches en alojamientos reglados, y EGATUR cuenta todo el viaje, incluidas las noches en viviendas turísticas o casas de familiares y amigos.

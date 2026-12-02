# Limpieza y modelado de datos: gasto de turistas internacionales

*Resumen del proceso en Power Query y Power BI, desde la tabla cruda hasta el modelo actual*

## 1. La tabla cruda (el CSV original)

- Una sola tabla con 5 columnas: `País de residencia`, `Tipo de dato`, `Gastos y duración media de los viajes`, `Periodo` y `Total`.
- Todo venía mezclado: 4 tipos de dato (dato base, tasas, acumulados) y 4 variables (gasto total, gasto medio, gasto diario, duración).
- `Total` era **texto** en formato español (`14.488,06`), con valores no disponibles como `..` y `""`.
- `Periodo` era **texto** (`2026M09`), no una fecha.

## 2. Cambios en `Gastos_Principal_2` (la tabla original limpia)

| Problema de origen | Qué hicimos | Resultado |
|---|---|---|
| Encabezados sin reconocer | Promover encabezados | Las columnas ya tienen nombre |
| `Total` en texto con formato español | Cambiar tipo con configuración regional (Español, número decimal) | `14.488,06` pasa a `14488,06`, numérico |
| `..` y `""` daban error | Reemplazar errores por `null` | Los datos no disponibles quedan vacíos, no en 0 |
| Posibles espacios invisibles | Recortar y limpiar el texto | Los filtros no fallan por espacios |
| Nombres de columna | Renombrado (por ejemplo, `País de residencia` a `País_residencia`) | Nombres más manejables |
| `Periodo` era texto | Columna personalizada que convierte `2026M09` en `01/09/2026`, tipo Fecha, y se quita la de texto | `Periodo` es ya una fecha real |
| Columna con el mismo nombre | Se renombró la nueva `Fecha` a `Periodo` | Una sola columna, bien tipada |

Esta tabla sigue conteniendo **todos los tipos de dato**. Por eso `Total` marca un 99 % válido y un pequeño porcentaje de vacíos.

## 3. Las dos tablas derivadas

Se crearon para que cada una tenga un solo tipo de medida y no se mezclen euros, días y porcentajes.

| Tabla | Filtro por `Tipo de dato` | Contenido |
|---|---|---|
| `Datos_Base` | Solo "Dato base" | Valores reales: gasto en euros, gasto medio, duración en días |
| `Tasa_Variación` | Solo "Tasa de variación anual" | Variación porcentual respecto al mismo mes del año anterior |

- `Datos_Base` tiene 0 % de vacíos, porque los datos base no tienen huecos.
- `Tasa_Variación` tiene un 2 % de vacíos: son los `..` de 2021, donde no se puede calcular una tasa respecto a un mes con valor 0.
- Los **acumulados** y las **tasas acumuladas** quedaron fuera, porque repiten información que ya se puede calcular a partir de los datos mensuales.

## 4. Lo hecho en Power BI (modelo)

- **Tabla `Calendario`** creada con DAX: una fila por mes (día 1), con `Date`, `Anio`, `MesNum` y `Mes`. Tiene 135 filas, de octubre de 2015 a diciembre de 2026.
- **Dos relaciones** "varios a uno", activas:
  - `Datos_Base[Periodo]` hacia `Calendario[Date]`
  - `Tasa_Variación[Periodo]` hacia `Calendario[Date]`
- **Primer gráfico de líneas** iniciado, con `Calendario[Date]` en el eje y `Total` en los valores.

## 5. Cosas por revisar

1. **Pasos repetidos en las tablas derivadas.** `Datos_Base` y `Tasa_Variación` tienen su propio paso *Personalizada agregada*, que repite el trabajo de fechas ya hecho en `Gastos_Principal_2`. El resultado es correcto, pero puede sobrar. Conviene revisar el Editor avanzado de cada una.
2. **`Gastos_Principal_2` se carga al modelo** aunque no se use en los gráficos. Se puede desactivar su carga (clic derecho, *Habilitar carga*) u ocultarla en la vista de informe.
3. **El calendario llega a diciembre de 2026**, pero los datos acaban en septiembre. Octubre a diciembre saldrán vacíos en los gráficos.
4. **Pendientes:** ordenar `Mes` por `MesNum`, filtrar el gráfico por "Gasto total" y crear las medidas (gasto total, variación anual, etc.).

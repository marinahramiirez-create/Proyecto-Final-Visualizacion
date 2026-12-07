# Cambios v10 → v11

Fecha: 07/12/2026. Autor: Esteban.

## Modelo
- **Nueva columna `Dim_Region[Región]`.** Es la etiqueta sin código ("Andalucía" en lugar de "01 Andalucía"). La clave `Region_EGATUR` no cambia, así que las relaciones siguen intactas, pero queda oculta.
- **Columnas ocultas:**
  - todas las claves de relación de las tablas de hechos (Fecha, Region_EGATUR, Pais_estandar, 'País de residencia', CCAA);
  - `Fact_Ocupacíon_Pais[Mercado_EGATUR]`, que no tiene relación;
  - `Dim_CCAA[Region_EGATUR]` y `Dim_Pais[Mercado_EGATUR]`, las claves internas del copo de nieve.
- **Columnas numéricas que ya tienen medida, también ocultas:**
  - gasto, turistas y días de Fact_Gasto_CCAA;
  - viajeros y pernoctaciones de Fact_Ocupacion_CCAA;
  - viajeros de Fact_Ocupacíon_Pais y de Fact_Viajeros_EGATUR;
  - visitantes de frontera.

  **Regla: en los visuales se usan siempre las medidas de `_Medidas`, nunca las columnas.**
- **"No resumir"** en los promedios del INE (gasto medio por persona, gasto medio diario, duración media), en `Fact_Gasto_CCAA[Año]` y en `Calendario[Año]` y `[MesNum]`.

## Página "Tablas de comprobación"
- Formato: Arial, tarjetas blancas, encabezados azul marino `#1F3A5F`, filas alternas y fondo `#EEF1F5`. Sirve de guía de estilo para el resto de páginas.
- Tabla B usa `Viajeros hotel por país` (INE tabla 7).
- Las etiquetas indican la fuente: "Viajeros hotel (INE t5)" por región y "(INE t7)" por país. **Difieren unos 4,2 M** por cobertura de países: la t5 no tiene "Resto de la UE" ni "Resto del Mundo", y sí tiene China. Ver `MEDIDAS_V10.md`.

## Validación (año 2025)
- **Gasto 134.743,33 M€** (+6,82 % sobre 2024). **Turistas 96.798.902.** Gasto por turista **1.391,99 €.** Gasto diario **195,18 €.** Duración **7,13 días.**
- Los totales cuadran entre las tablas por mercado, por región y el resumen.
- El gasto mensual suma 134.743,34, un céntimo más que el anual, por el redondeo del INE entre tablas.

## Nota técnica
El proyecto también está guardado como `.pbip` (carpetas de texto), que facilita revisar cambios en GitHub. El entregable sigue siendo el `.pbix`.

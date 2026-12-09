# Cambios v12 → v13

Fecha: 09/12/2026. Autor: Esteban.

**Qué recoge:** el equipo elige la **Opción 1 · Índice de valor** como página del informe. Las otras dos propuestas se eliminan y se ajusta el formato de la página elegida.

## 1. Modelo

**Sin cambios.** Las 12 tablas, las 11 relaciones, las medidas (incluida `Índice de valor`) y la columna calculada `Dim_Region[Región]` son iguales que en la v12.

## 2. Informe

**Páginas**

| v12 | v13 |
|---|---|
| Opción 1 · Índice de valor | **Opción 1. Índice de valor** (página de aterrizaje) |
| Opción 2 · Peso por región | Eliminada |
| Opción 3 · Burbujas | Eliminada |
| Tablas de Comprobación (oculta) | Igual, sigue oculta |

**Cambios en la página Opción 1**
- **Títulos sin el punto medio "·".** Ahora usan punto o dos puntos:
  - "Pregunta: ¿Qué mercados dejan más gasto por turista? (€)"
  - "H1. Los que traen más turistas ¿dejan más gasto diario?" (se quita la referencia a "barras" y "línea")
  - "H2. Índice de valor (% gasto / % turistas) por región."
- **Matriz de H2, escala de color más contrastada:**
  - Por encima de 1: azul `#41A4FF` (antes `#7FA6CF`).
  - Por debajo de 1: rojo `#D64550` (antes `#E7B8A8`).
  - El centro sigue en 1 en blanco.
  - Se fija el **color de fuente en negro** para que los números se lean igual sobre cualquier fondo.

**Sin cambios:** el título de la página (las dos preguntas), el segmentador de año, el segmentador de región, los 4 KPI y el ranking de gasto por turista, salvo su título.

## 3. Pendiente para la siguiente versión

- [ ] **Gráfico de H1:** sigue siendo el combinado de barras y línea con dos ejes, que el profesor desaconsejó en clase. En la carpeta `pbip_Pruebas` está la **Opción 1.1**, que lo sustituye por **dos gráficos de barras alineados**: la cuota de turistas y el gasto medio diario, ordenados igual, sin doble eje. Falta decidir si se pasa a la versión principal.
- [ ] **Formato de los KPI:** siguen con unidades automáticas y salen "€ 134,74 mil" (son 134.743 M€) y "€ 1,39 mil" (son 1.392 €). Hay que fijar las unidades de visualización de cada tarjeta.
- [ ] **Leyenda de la matriz:** el título ya no dice "azul > 1 > rojo". Hay que explicarlo en el subtítulo, en una nota o en la memoria ("1 = gasta lo que le corresponde por su peso").
- [ ] **Etiquetas de las barras:** en el gráfico más largo, la etiqueta de Resto del Mundo queda dentro de la barra y no se lee. Se arregla con Etiquetas → Posición: Extremo exterior y un máximo fijo en el eje.
- [ ] **Resto del Mundo:** decidir si se añade el desglose de la EOH (EE. UU., resto de América, otros europeos) como tooltip.

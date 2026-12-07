# Cambios v11 → v12

Fecha: 07/12/2026. Autor: Esteban.

**Qué recoge:** la primera versión del informe (lo que se evalúa en "Diseño del informe", 25 %). El enunciado pide **un informe de una sola página que responda a la pregunta**. En la v12 hay **tres propuestas de esa página** para que el grupo elija una. Las otras dos se borran después.

## 1. Modelo: medida nueva

| Medida | Fórmula | Formato | Para qué |
|---|---|---|---|
| `Índice de valor` | `DIVIDE([% Cuota de gasto], [% Cuota de turistas])` | `0.00` | H2: compara el valor de cada mercado con la media de cada región |

**Cómo se lee:** 1 = el mercado deja la parte del gasto que le corresponde por su número de turistas. Más de 1 = aporta más valor que volumen. Menos de 1 = aporta más volumen que valor.

**Por qué funciona:** el índice es igual al gasto por turista del mercado dividido entre el gasto por turista medio. Por ejemplo, Francia en 2025: 907,80 € / 1.391,99 € = **0,65**, es decir, gasta un 35 % menos que el turista medio. Como compara cada región con su propia media, quita el efecto de que Madrid sea "cara" para todos, y también el de la inflación cuando se comparan años.

**Por qué no la brecha en p.p.:** la medida `Brecha de valor (p.p.)` sigue en el modelo, pero no se usa en el informe. Restar porcentajes (−4,59 p.p.) es más difícil de explicar que dividirlos (0,65).

## 2. Informe: tres opciones de página

**Común a las tres:**
- **Título:** la pregunta de negocio.
- **Segmentador de año:** desplegable, 2025 por defecto, selección única.
- **4 KPI:** gasto total, turistas, gasto por turista y variación interanual.
- **Ranking de gasto por turista por mercado:** responde a la pregunta principal.
- **Estilo:** el de la página de comprobación (Arial, tarjetas blancas, azul `#1F3A5F`, fondo `#EEF1F5`).

| Página | H1 (volumen frente a valor) | H2 (cambia según la región) |
|---|---|---|
| **Opción 1 · Índice de valor** | Combinado: barras = `% Cuota de turistas`, línea = `Gasto diario (€)` por mercado | Matriz mercado × región con el `Índice de valor`, en escala de color con el centro en 1 (rojo < 1 < azul) |
| **Opción 2 · Peso por región** | Igual que la opción 1 | Matriz mercado × región con el `% Cuota de gasto` (cada columna suma 100 %), en escala de color |
| **Opción 3 · Burbujas** | Dispersión: X = `% Cuota de turistas`, Y = `Gasto diario (€)`, tamaño = `Gasto total (M€)`, con un segmentador de región | Matriz del `Índice de valor`. El segmentador de región no la filtra (interacción desactivada). |

La antigua "Página 1", que estaba vacía, pasa a ser la Opción 1. La página **Tablas de Comprobación** sigue oculta y no cambia.

## 3. Primeros hallazgos (2025)

- **Pregunta principal:** Resto del Mundo (1.661 €) y Países Nórdicos (1.615 €) dejan más gasto por turista. Francia (908 €) e Italia (956 €) dejan menos.
- **H1, se cumple en parte:** Resto del Mundo es a la vez el mercado con más volumen (43 % de los turistas) y el de mayor gasto diario (234 €). Pero entre los mercados europeos no hay relación entre volumen y gasto diario:

  | Mercado | Puesto en volumen | Gasto diario | Puesto en gasto diario |
  |---|---|---|---|
  | Reino Unido | 2.º | 183,51 € | 2.º |
  | Francia | 3.º | 131,69 € | último |
  | Países Nórdicos | último (5 %) | 174,96 € | 3.º |

  Los nórdicos gastan más al día que alemanes, italianos y franceses.
- **H2, se cumple:**
  - **El índice de valor cambia mucho según el destino.** Los nórdicos dan 1,29 en la C. Valenciana y 1,26 en Andalucía, pero 0,66 en Madrid. Alemania da 1,13 en Otras CC. AA. y 0,55 en Madrid.
  - **El peso también cambia.** El 86 % del gasto de Madrid viene de Resto del Mundo. En Canarias, Reino Unido aporta el 35 %, y en Baleares Alemania aporta el 29 %.

## 4. Pendiente de la página elegida

- **Formato de los KPI:** las tarjetas usan las unidades automáticas y salen "€ 134,74 mil" (son 134.743 M€) y "€ 1,39 mil" (son 1.392 €). Hay que fijar las unidades de visualización de cada tarjeta.
- **Color de las barras del combinado:** salen en azul por defecto, y deberían ser grises para que se distingan de la línea.
- **Tamaño de las tablas y matrices:** según el estilo que defina Esteban.
- **Borrar las dos opciones** que no se elijan.

## 5. Preguntas que nos puede hacer el profe

- **¿Qué significa un índice de 0,65?** Que cada turista de ese mercado gasta un 35 % menos que el turista medio de ese destino.
- **¿Por qué H1 con gasto diario y no con gasto por turista?** Porque así lo plantea la hipótesis. El gasto por turista depende de cuántos días dura el viaje, y el diario quita ese efecto.
- **¿Por qué la conclusión de H1 es "parcial"?** Porque Resto del Mundo rompe el patrón: es grande y además gasta mucho. Es un agregado heterogéneo (EE. UU., Latinoamérica, Asia…), porque EGATUR solo desglosa cinco mercados europeos.
- **¿Por qué el total del índice es 1,00 en todas las regiones?** Porque en el total la cuota de gasto y la de turistas valen las dos 100 %.

## Nota técnica

El proyecto se trabaja también como **`.pbip`** (carpeta `pbip_v11`). El informe y el modelo se guardan como archivos de texto: el informe en JSON y el modelo en TMDL. Así los cambios se pueden revisar en GitHub y Power BI indica exactamente qué falla si algo está mal. El entregable sigue siendo el `.pbix`.

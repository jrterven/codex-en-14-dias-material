# Día 1 · Registro de gastos

El archivo de este ejercicio reúne 42 movimientos ficticios de noviembre de 2026. Puedes usarlo para practicar la lectura, la visualización y la edición de un archivo local.

## Descarga el archivo

1. Abre [Descargar gastos.csv](https://raw.githubusercontent.com/jrterven/codex-en-14-dias-material/dia-01-v1.1/dia-01/gastos.csv).
2. Si el navegador muestra el CSV como texto, usa **Guardar como**. Guárdalo con el nombre `gastos.csv` dentro de una carpeta nueva llamada `gastos-practica`. Si tu sistema muestra extensiones de archivo, comprueba que la última sea `.csv`.
3. En la vista **Codex** de la aplicación de escritorio, abre la carpeta con **Comando+O** en Mac o **Ctrl+O** en Windows. En **Work in**, elige **This computer** si aparece el selector.

La descarga apunta a la versión `dia-01-v1.1` para que los datos coincidan con los resultados del libro.

## Qué contiene el CSV

El archivo está codificado en UTF-8. Usa comas para separar columnas, punto decimal en los importes y comillas dobles cuando un campo contiene una coma. La primera fila contiene los nombres de las columnas.

| Columna | Contenido | Ejemplo |
| --- | --- | --- |
| `id` | Identificador único del movimiento | `G006` |
| `fecha` | Fecha en formato año-mes-día | `2026-11-04` |
| `comercio` | Comercio o proveedor ficticio | `Papelería Horizonte` |
| `concepto` | Descripción del gasto | `Papel y tinta para el trabajo` |
| `categoria` | Grupo en el que se clasifica el gasto | `Trabajo` |
| `medio_pago` | Medio utilizado para pagar | `Tarjeta de crédito` |
| `importe` | Cantidad en pesos, con dos decimales | `500.00` |
| `moneda` | Moneda de la operación | `MXN` |

Cada fila representa un gasto. Todos los importes son positivos. Un mismo comercio o importe puede aparecer varias veces porque corresponde a compras distintas.

## Tarea 1 · Lee y comprueba los gastos

Pide a Codex que cuente los movimientos y sume `importe`. Al comparar su respuesta, busca estos datos.

| Dato | Valor esperado |
| --- | --- |
| Archivo | `gastos.csv` |
| Movimientos | 42 |
| Periodo | Del 1 al 30 de noviembre de 2026 |
| Total | 21,764.55 MXN |

La redacción puede variar de un chat a otro. Con la misma versión del archivo y la misma operación, el conteo y la suma deben coincidir.

## Tarea 2 · Grafica el gasto por categoría

Pide una gráfica de barras horizontales con los subtotales ordenados de mayor a menor. Guarda el resultado como `gastos-por-categoria.svg` en `gastos-practica` y ábrelo desde Codex o en tu navegador. El [archivo de referencia](ejemplos/gastos-por-categoria.svg) muestra un resultado posible.

| Categoría | Subtotal en MXN |
| --- | ---: |
| Vivienda | 8,275.00 |
| Alimentación | 3,701.10 |
| Servicios | 2,043.16 |
| Transporte | 2,013.00 |
| Trabajo | 1,782.90 |
| Salud | 1,631.79 |
| Ocio | 1,186.00 |
| Compras | 1,131.60 |
| **Total** | **21,764.55** |

## Tarea 3 · Edita el CSV local

Pide que Codex agregue la columna `requiere_revision` al final de tu copia de `gastos.csv`. Escribe `SI` en mayúsculas y sin acento cuando el importe sea de 500.00 MXN o más, y `NO` cuando sea menor.

Abre de nuevo `gastos.csv` en la carpeta de práctica. Comprueba que tenga 42 movimientos, que la columna nueva aparezca al final y que las ocho columnas de partida conserven sus datos. Debes encontrar **11 filas con `SI`** y **31 con `NO`**. Compara, por ejemplo, `G006` (500.00 MXN, `SI`) y `G039` (499.99 MXN, `NO`).

Si Excel muestra caracteres extraños en nombres o categorías, [importa el archivo como texto o CSV](https://support.microsoft.com/en-us/excel/opening-csv-utf-8-files-correctly-in-excel). Elige UTF-8 como origen del archivo y coma como separador.

El [CSV editado de referencia](ejemplos/gastos-con-revision.csv) te sirve para comparar tu resultado. Si quieres volver a practicar desde el principio, descarga de nuevo el archivo original y guárdalo en una carpeta nueva.

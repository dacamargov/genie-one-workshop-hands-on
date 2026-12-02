---
name: analisis-cartera-riesgo
description: Analiza la calidad y el riesgo de la cartera de crédito. Úsala cuando pidan el "análisis de cartera", el "análisis de riesgo", la "calidad de la cartera", el "índice de mora" o la "cartera por calificación". Desglosa cartera por producto, regional, calificación de riesgo y días de mora, y resalta las concentraciones de riesgo.
---

# Análisis de cartera y riesgo

Evalúa qué tan sana está la cartera de crédito y dónde se concentra el riesgo.

## Fuente de datos

Usa `tbl_sb_dato_operacion` (una fila por operación activa). Para el nombre del cliente cruza con
`tbl_sb_dato_cliente` por `do_codigo_cliente = dc_cliente` (ambos BIGINT). Valores monetarios en **millones de COP**.

Definiciones:
- Saldo = `do_saldo`; producto = `do_subproducto`; regional = `do_regional`.
- Mora: `do_estado_cobranza` ('EN MORA'/'AL DIA'); días de mora = `do_edad_mora`.
- Calificación de riesgo = `do_calificacion` (A, B, C, D, E; A es la mejor).
- Índice de mora = saldo en mora / saldo total de la cartera.

## Qué calcular

1. **Índice de mora global** y saldo total de la cartera.
2. **Distribución por calificación** (A a E): saldo y % del total; resalta el peso de C, D y E.
3. **Mora por producto** (`do_subproducto`): saldo en mora y % de mora de cada producto, ordenado por saldo en mora.
4. **Concentración por regional** (`do_regional`): saldo total y saldo en mora.
5. **Distribución por altura de mora** (tramos de `do_edad_mora`: al día, 1-30, 31-90, 91-180, >180 días).
6. **Top 10 operaciones en mora** por saldo, con nombre del cliente, producto, regional, días de mora y calificación.

## Formato de salida

- Título: **"Análisis de cartera y riesgo — corte del {fecha}"**.
- Un gráfico de barras para la distribución por calificación y otro para la mora por producto.
- Tabla con el top 10 de operaciones en mora.
- Cierra con una lectura ejecutiva (¿la cartera está sana o deteriorada?) y 3 acciones recomendadas.
- Tono ejecutivo, en español. No muestres SQL salvo que lo pidan.

## Parámetros opcionales

- Si el usuario indica una **regional**, **producto** o **calificación**, filtra todo el análisis a ese valor.

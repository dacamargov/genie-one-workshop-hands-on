---
name: briefing-portafolio-360
description: Genera un briefing ejecutivo del portafolio del banco (clientes, cartera de crédito y captación). Úsala siempre que pidan un "briefing ejecutivo del portafolio", un "briefing del portafolio", el "estado del portafolio", el "resumen del portafolio" o la "foto del portafolio". Resume clientes, cartera por producto, índice de mora y calificación, captación por producto, top de regionales y alertas accionables, en millones de COP.
---

# Briefing ejecutivo del portafolio

Produce un informe ejecutivo del estado del portafolio del banco, listo para presentar en comité.

## Fuentes de datos

- Cartera de crédito: `tbl_sb_dato_operacion`. Saldo = `SUM(do_saldo)`; producto = `do_subproducto`; regional =
  `do_regional`; mora = `do_estado_cobranza` ('EN MORA'/'AL DIA'); calificación = `do_calificacion` (A..E).
- Captación: `tbl_sb_dato_pasivas`. Saldo = `SUM(dp_saldo_disponible)`; producto = `dp_categoria_producto`
  (AHORROS, CORRIENTE, CDT).
- Clientes: `tbl_sb_dato_cliente` (`dc_cliente`, `dc_banca`, `dc_segmento`).

Valores monetarios en **pesos colombianos (COP)**; repórtalos en **millones de COP** redondeados a un decimal.

## Qué calcular

1. **Resumen general:** número de clientes, saldo total de la cartera de crédito y número de operaciones.
2. **Composición de la cartera por producto** (`do_subproducto`): saldo y % sobre el total, ordenado por saldo.
3. **Calidad de la cartera:** índice de mora = saldo en mora (`do_estado_cobranza='EN MORA'`) / saldo total; y
   distribución del saldo por calificación de riesgo (A a E).
4. **Captación por producto** (`dp_categoria_producto`): saldo y número de cuentas de AHORROS, CORRIENTE y CDT.
5. **Top 3 regionales** (`do_regional`) por saldo de cartera.
6. **Alertas accionables (3):** por ejemplo, productos o regionales que concentran el riesgo, peso del saldo en
   calificaciones C-D-E, o dependencia de CDT en el fondeo. Cada alerta debe sugerir una acción.

## Formato de salida

- Título: **"Briefing del portafolio — corte del {fecha}"**.
- Secciones con subtítulos en negrita y viñetas; incluye una tabla para la composición de la cartera por producto.
- Cierra con las 3 alertas en una lista numerada, cada una con una acción recomendada.
- Tono ejecutivo, en español, conciso. No muestres SQL salvo que lo pidan.

## Parámetros opcionales

- Si el usuario indica una **regional** (o tiene una memoria con su regional), filtra todo el briefing a esa regional.
- Si pide comparar con el **corte anterior**, incluye la variación del saldo de cartera por producto.

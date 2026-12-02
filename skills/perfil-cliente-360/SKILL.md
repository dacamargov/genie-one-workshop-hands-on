---
name: perfil-cliente-360
description: Arma la visión 360° de un cliente del banco. Úsala cuando pidan el "perfil del cliente", la "vista 360 del cliente", la "ficha del cliente", "todo sobre un cliente" o la información completa de un cliente por su nombre o identificación. Reúne datos del cliente, sus créditos, su captación, sus garantías y su transaccionalidad.
---

# Visión 360° del cliente

Dado un cliente (por nombre o identificación), reúne toda su relación con el banco en una sola ficha ejecutiva.

## Fuentes de datos y llaves

El cliente se identifica con `tbl_sb_dato_cliente.dc_cliente` (BIGINT). Cruza así:
- Créditos: `tbl_sb_dato_operacion` por `do_codigo_cliente = dc_cliente`.
- Captación: `tbl_sb_dato_pasivas` por `dp_cliente = dc_cliente`.
- Dirección/ciudad: `tbl_sb_dato_direccion` por `dd_cliente = dc_cliente`.
- Oficina y regional: `tbl_sb_dato_oficina` por `do_oficina = dc_oficina` (usa `do_distrito` como regional).
- Garantías: `tbl_sb_dato_garantia` por `CAST(dg_toperacion AS BIGINT) = do_operacion` (de sus operaciones).
- Transacciones: `tbl_reptransaccionesdiarias` por `md_cuenta = dp_numero_contrato` (de sus cuentas).

Valores monetarios en **millones de COP**.

## Qué incluir

1. **Datos del cliente:** nombre, identificación, tipo de ente (natural/jurídico), banca, segmento, calificación de
   riesgo (`dc_calif_riesgo`), ingresos (`dc_monto_ingresos`), oficina y regional, oficial asignado (`dc_funcionario`).
2. **Cartera de crédito:** sus operaciones con producto, saldo, estado de mora, días de mora y calificación; saldo
   total de crédito.
3. **Captación:** sus cuentas (ahorros, corriente, CDT) con saldo; saldo total captado.
4. **Garantías:** garantías asociadas a sus créditos (tipo y valor de cobertura).
5. **Transaccionalidad:** resumen de consignaciones vs retiros de sus cuentas (número y monto) y flujo neto.
6. **Lectura de relación:** rentabilidad/riesgo del cliente y 2-3 oportunidades (vinculación, retención o gestión de
   riesgo).

## Formato de salida

- Título: **"Visión 360° — {nombre del cliente}"**.
- Secciones con subtítulos en negrita; tablas para créditos y para cuentas de captación.
- Si no se especifica un cliente, pide el nombre o la identificación antes de continuar.
- Tono ejecutivo, en español, conciso. No muestres SQL salvo que lo pidan.

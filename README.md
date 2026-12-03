# Workshop Genie One

Workshop hands-on para usar [Genie One](https://docs.databricks.com/aws/en/genie-one/) para responder preguntas,
automatizar reportes y tomar acciones sobre la **visión 360° del cliente y su portafolio** (clientes, cartera de
crédito, captación, garantías y transaccionalidad), en lenguaje natural y **sin escribir SQL**.

El recorrido es el siguiente:

1. Cada participante va **bajando por esta página** y copiando/pegando los prompts tal cual: primero preguntas de
   negocio sobre la cartera y el riesgo, luego captación, clientes y transaccionalidad; después memoria, *skills*,
   artefactos, presentaciones, tareas programadas y conectores.
2. *(Opcional)* El facilitador puede crear una sola vez un **Genie Agent** (sección 3) para curar el contexto y afinar
   la precisión. **No es obligatorio:** Genie One ya responde sobre tus tablas directamente, apoyándose en la
   **ontología de Unity Catalog** (los comentarios de tablas y columnas, métricas y semántica que traen tus datos).

> 📊 **Datos reales, mismo esquema.** Este workshop se corre sobre **tus propias tablas** del core bancario (las mismas
> que ya tienes en producción). No se generan datos: Genie One trabaja sobre tu catálogo y esquema tal cual. Las cifras de
> "respuesta esperada" que aparecen abajo son de un entorno de ejemplo y sirven solo como referencia de **cómo debe
> verse** una buena respuesta.
>
> 🧪 **¿No tienes los datos a mano para practicar?** Ejecuta el notebook
> [`notebooks/generar_tablas_workshop.py`](notebooks/generar_tablas_workshop.py) en Databricks: crea las **10 tablas**
> con su esquema exacto y las puebla con **datos sintéticos** (parametrizable por catálogo, esquema y nº de clientes).
> Así reproduces el entorno de ejemplo de este README. Con datos reales, sáltalo.

---

## 1. Prerrequisitos

| Requisito | Detalle |
|---|---|
| **Workspace Databricks** | Con **Unity Catalog** y **Genie One** habilitados. |
| **SQL Warehouse** | Cada participante necesita `CAN USE` sobre un warehouse **Pro o Serverless**. Genie One usa **Auto** por defecto. |
| **Entitlement** | *Workspace access* o *Databricks SQL access* (no basta *consumer* para crear skills/agents). |
| **Databricks Assistant** | Habilitado (requisito de Genie). |
| **Tus tablas del core** | Las 10 tablas del esquema (ver sección 2) cargadas en un catálogo/esquema sobre el que tengas acceso. |

> 👤 **Facilitador:** la sección 3 (crear un Genie Agent) es **opcional**. Si decides usarlo, créalo **antes** del
> workshop y compártelo con los participantes.

---

## 2. Las tablas del workshop

El workshop arma una **visión 360° del cliente**: quién es, qué productos tiene (créditos y captación), sus garantías y
su actividad. Son 10 tablas que se cruzan por el **código de cliente** y por el **número de operación**.

| Tabla | Qué contiene |
|---|---|
| `tbl_sb_dato_cliente` | Maestro de clientes: identificación, nombre, tipo de ente, segmento, banca, ingresos, calificación de riesgo, oficina y oficial. |
| `tbl_sb_dato_operacion` | Operaciones activas (cartera de crédito): producto, montos, saldo, días de mora, calificación y regional. |
| `tbl_sb_dato_pasivas` | Productos de captación: cuentas de ahorro, corriente y CDT, con saldos. |
| `tbl_sb_dato_cuota_pry` | Proyección de cuotas de cada crédito (capital, interés, vencimientos). |
| `tbl_sb_dato_garantia` | Garantías (hipotecarias y prendarias) asociadas a las operaciones. |
| `tbl_sb_dato_deudores` | Rol del cliente en cada operación (titular, codeudor). |
| `tbl_sb_dato_direccion` | Direcciones y ciudad del cliente. |
| `tbl_sb_dato_oficina` | Oficinas: ciudad y regional. |
| `tbl_sb_dato_funcionario` | Funcionarios / gestores comerciales. |
| `tbl_reptransaccionesdiarias` | Transacciones diarias de las cuentas (consignaciones y retiros). |

**Cómo se cruzan las tablas:**

- **Por cliente:** `tbl_sb_dato_cliente.dc_cliente` = `tbl_sb_dato_operacion.do_codigo_cliente` =
  `tbl_sb_dato_pasivas.dp_cliente` = `tbl_sb_dato_direccion.dd_cliente` = `tbl_sb_dato_deudores.de_cliente`.
- **Por oficina:** `tbl_sb_dato_oficina.do_oficina` con `dc_oficina` (cliente), `do_oficina` (operación) y `dp_oficina`
  (pasivas). La **regional** está en `tbl_sb_dato_oficina.do_distrito` y, denormalizada, en `tbl_sb_dato_operacion.do_regional`.
- **Por operación:** `tbl_sb_dato_operacion.do_operacion` con las cuotas, garantías y roles.

> ⚠️ **El número de operación tiene tipos distintos:** es numérico en `tbl_sb_dato_operacion.do_operacion` y texto en
> `tbl_sb_dato_cuota_pry.dc_toperacion`, `tbl_sb_dato_garantia.dg_toperacion` y `tbl_sb_dato_deudores.de_toperacion`.
> Para cruzarlas hay que convertir **ambos lados** con `CAST(... AS BIGINT)`. Genie One lo resuelve por ti en lenguaje
> natural y, si creas el Genie Agent (sección 3, opcional), queda explícito en sus instrucciones. En cualquier caso,
> los participantes nunca lidian con eso.

---

## 3. (Opcional) Afinar la precisión con un Genie Agent

> ℹ️ **Este paso es opcional.** Genie One ya responde sobre tus tablas directamente, apoyándose en la **ontología de
> Unity Catalog** (los comentarios de tablas y columnas que ya traen tus datos). **No necesitas un Genie Agent para
> empezar el workshop**; puedes saltar a la sección 4.

Cuando Genie One recibe una pregunta, primero busca un **Genie Agent** relevante; si lo encuentra, lo usa, y **si no,
responde buscando directamente en tus datos y tu ontología**
([cómo funciona el chat](https://docs.databricks.com/aws/en/genie-one/chat)). Por eso crear un Agent curado es una forma
de **subir la precisión y el enrutamiento** —especialmente útil cuando hay muchas tablas o cruces delicados, como el
`CAST` entre operación y cuotas—, no un requisito para que Genie One funcione.

> 👤 **Si decides crearlo, lo hace solo el facilitador, una sola vez.** Los participantes **no** pasan por aquí: empiezan
> en la sección 4 y en todo el workshop solo escriben en lenguaje natural, nunca código.

**Pasos (una sola vez):**

1. En la barra lateral abre **Genie** y crea un nuevo agente (**New**).
2. Aparece la pantalla **"What should your Genie Agent do?"** con dos opciones: describirlo en lenguaje natural o
   **seleccionar las tablas manualmente**. Ambas funcionan; para este ejercicio lo haremos **seleccionando las tablas
   manualmente**, pero también puedes crearlo describiendo las tablas en lenguaje natural. Nombra el agente **`Banca360`**.
3. Al seleccionar las tablas, primero **busca el catálogo y el esquema donde están tus tablas** y ábrelos; allí
   selecciona las 10 tablas del workshop. Con tu catálogo y esquema reales, las tablas son:

```text
<catalogo>.<esquema>.tbl_sb_dato_cliente
<catalogo>.<esquema>.tbl_sb_dato_operacion
<catalogo>.<esquema>.tbl_sb_dato_pasivas
<catalogo>.<esquema>.tbl_sb_dato_cuota_pry
<catalogo>.<esquema>.tbl_sb_dato_garantia
<catalogo>.<esquema>.tbl_sb_dato_deudores
<catalogo>.<esquema>.tbl_sb_dato_direccion
<catalogo>.<esquema>.tbl_sb_dato_oficina
<catalogo>.<esquema>.tbl_sb_dato_funcionario
<catalogo>.<esquema>.tbl_reptransaccionesdiarias
```

4. En **General instructions** del agente, pega este texto:

```text
Eres un asistente de análisis para un banco. Respondes preguntas sobre los clientes y su portafolio: la cartera de
credito, la captacion (cuentas de ahorro, corriente y CDT), las garantias y la transaccionalidad.

Reglas de negocio:
- Los valores monetarios estan en pesos colombianos (COP). Reporta cifras grandes en millones de COP, redondeadas.
- CARTERA DE CREDITO = tbl_sb_dato_operacion. El saldo de la cartera es SUM(do_saldo). El producto es do_subproducto
  (o do_clase_cartera: CONSUMO, VIVIENDA, COMERCIAL, MICROCREDITO). La regional es do_regional.
- MORA: do_estado_cobranza vale 'EN MORA' o 'AL DIA'; do_edad_mora son los dias de mora. El indice de mora es el saldo
  en mora (do_estado_cobranza='EN MORA') dividido por el saldo total de la cartera.
- CALIFICACION DE RIESGO de la operacion: do_calificacion (A, B, C, D, E; A es la mejor).
- CAPTACION = tbl_sb_dato_pasivas. El saldo captado es SUM(dp_saldo_disponible). El tipo de producto es
  dp_categoria_producto (AHORROS, CORRIENTE, CDT).
- CLIENTE = tbl_sb_dato_cliente: dc_segmento, dc_banca (PERSONAS o EMPRESAS), dc_calif_riesgo, dc_monto_ingresos.
- GARANTIAS = tbl_sb_dato_garantia: dg_garantia (HIPOTECARIA, PRENDARIA), dg_cobertura es el valor cubierto.
- TRANSACCIONES = tbl_reptransaccionesdiarias: md_signo 'C' es credito/consignacion y 'D' es debito/retiro; md_valor es
  el monto; md_cuenta es la cuenta (cruza con tbl_sb_dato_pasivas.dp_numero_contrato).

Llaves para cruzar:
- Por cliente (todas BIGINT, cruce directo): tbl_sb_dato_cliente.dc_cliente = tbl_sb_dato_operacion.do_codigo_cliente =
  tbl_sb_dato_pasivas.dp_cliente = tbl_sb_dato_direccion.dd_cliente = tbl_sb_dato_deudores.de_cliente.
- Por oficina: tbl_sb_dato_oficina.do_oficina con dc_oficina / do_oficina / dp_oficina. La regional de un cliente o de
  una cuenta se obtiene uniendo a tbl_sb_dato_oficina y usando do_distrito.
- Por operacion: tbl_sb_dato_operacion.do_operacion es numerico y dc_toperacion / dg_toperacion / de_toperacion son
  texto; para cruzar convierte AMBOS lados con CAST(... AS BIGINT).

Estilo: responde en espanol, tono ejecutivo y conciso. Cuando sea util muestra una tabla o una visualizacion
(barras para rankings, torta para distribuciones) e incluye el total y el detalle.
```

5. **Guarda** y **comparte** el agente con los participantes: ábrelo y pulsa **Share** (CAN VIEW / CAN RUN).

> 🧑‍💻 Con las instrucciones de negocio del paso 4 es suficiente para el workshop. Opcionalmente, si el facilitador
> quiere afinar aún más la precisión, el panel del agente permite agregar **consultas de ejemplo** desde la misma
> interfaz de Genie. No es necesario para el ejercicio y los participantes nunca ven ni escriben código.

> ✅ Valida el agente preguntándole *"¿Cuántos clientes tengo y cuál es el saldo total de la cartera de crédito?"*: debe
> responder con el total y usar `tbl_sb_dato_operacion`. Prueba también *"¿Cuántas cuotas futuras hay por operación?"*
> para confirmar que hace bien el cruce con `CAST`.

---

## 4. Primeros pasos en el chat

📄 [Chat en Genie One](https://docs.databricks.com/aws/en/genie-one/chat).

Abre Genie One y haz clic en **New chat** (o usa el modo **Ask**). El compute está en **Auto**: no hay que configurar nada.

> ⚠️ **Importante — dónde escribir.** Todo el workshop (secciones 4 a 11) se hace en el chat de **Genie One**
> (**New chat / Ask**), **no** dentro del room de un Genie Space/Agent. Las funciones de skills, memoria, artefactos,
> presentaciones y tareas programadas viven en **Genie One**; si escribes dentro del room de un Genie Space, esas
> funciones no estarán disponibles. (Si creaste el Agent de la sección 3, Genie One lo usará automáticamente por detrás.)

Copia este primer prompt:

```text
¿Qué información de clientes y productos tengo disponible y qué puedo preguntarte?
```

Ahora pega este:

```text
¿Cuántos clientes tengo y cuál es el saldo total de la cartera de crédito?
```

**Verifica la respuesta:** haz clic en el ícono de **citación** para ver de qué tabla salió el dato y el SQL que ejecutó.
Las respuestas están gobernadas y corren con *tus* permisos de Unity Catalog.

Pide una visualización:

```text
Muéstrame el saldo de la cartera de crédito por producto en un gráfico de barras.
```

Refínala sin empezar de nuevo:

```text
Ahora ordénalo de mayor a menor y agrega el número de operaciones por producto.
```

> Respuesta esperada (entorno de ejemplo): crédito comercial e hipotecario a la cabeza, seguidos de vehículo, consumo,
> libranza, microcrédito y tarjeta.

---

## 5. Preguntas de negocio sobre la cartera de crédito

Tres preguntas, cada una con gráfico y un insight de negocio. Copia una, mira la respuesta y conversa el hallazgo
antes de pasar a la siguiente.

**a) ¿En qué productos está la cartera? — composición del portafolio de crédito**

```text
Muéstrame el saldo de la cartera de crédito por producto en un gráfico de barras, con el porcentaje que representa cada producto sobre el total. Dime cuáles concentran la mayor parte de la cartera.
```

> 💡 *Insight:* muestra de qué vive la cartera; pocos productos suelen concentrar la mayor exposición y ahí se juega el
> margen y el riesgo.

**b) ¿Dónde está concentrada geográficamente? — cartera por regional**

```text
¿Qué regionales concentran la cartera de crédito? Muéstrame el saldo por regional en un gráfico de barras ordenado de mayor a menor, e indícame qué porcentaje del total representan las 3 regionales más altas.
```

> 💡 *Insight:* si pocas regionales concentran la mayoría del saldo, ahí deben ir la gestión comercial y el seguimiento
> de riesgo.

**c) ¿Qué tan sana está la cartera? — mora y calificación de riesgo**

```text
Muéstrame el índice de mora de la cartera (saldo en mora sobre saldo total) y cómo se distribuye el saldo por calificación de riesgo (A a E) en un gráfico, resaltando cuánto saldo está en calificaciones C, D y E. Dime si la cartera está sana o deteriorada.
```

> 💡 *Insight:* une el índice de mora con la calificación; mucho saldo en C-D-E o un índice de mora alto son señales de
> deterioro que anticipan provisiones.

---

## 6. Captación, clientes y transaccionalidad

Tres preguntas que completan la visión 360°: cuánto nos confían los clientes, quiénes son y cómo se mueven sus cuentas.

**a) ¿Cuánto captamos y en qué productos? — ahorro, corriente y CDT**

```text
Muéstrame el saldo total de captación por tipo de producto (ahorros, corriente, CDT) en un gráfico, con el número de cuentas de cada tipo, y dime qué producto concentra la mayor parte de los recursos.
```

> 💡 *Insight:* el mix de captación marca el costo de fondeo; mucho CDT es más caro y más volátil que el saldo en cuentas
> de ahorro y corriente.

**b) ¿Quiénes son nuestros clientes? — segmento y banca**

```text
Muéstrame la distribución de clientes por banca (personas y empresas) y por segmento en un gráfico, e indícame qué segmento aporta más saldo de cartera de crédito.
```

> 💡 *Insight:* cruza cuántos clientes hay en cada segmento con cuánto negocio aportan; a veces pocos clientes empresa
> concentran gran parte de la cartera.

**c) ¿Cómo se mueven las cuentas? — transaccionalidad diaria**

```text
Muéstrame la transaccionalidad diaria de las cuentas separando consignaciones (crédito) de retiros (débito): número de transacciones y monto total de cada una, y dime el flujo neto. Si es posible, muéstralo por producto bancario.
```

> 💡 *Insight:* el flujo neto (consignaciones menos retiros) y la actividad por canal revelan la vitalidad de la base de
> clientes y oportunidades de vinculación.

---

## 7. Memoria y personalización

📄 [Personalizar Genie One](https://docs.databricks.com/aws/en/genie-one/personalization).

Genie One guarda memorias **privadas** cuando se lo pides. Crea una:

```text
Recuerda que soy gerente de la regional Valle y que, salvo que diga lo contrario, quiero ver siempre las cifras de mi regional y en millones de COP.
```

Ahora pregunta "a secas" y observa que ya filtra por tu regional:

```text
¿Cómo va mi cartera de crédito este corte?
```

Gestiona tus memorias:

```text
¿Qué memorias tienes guardadas sobre mí?
```

```text
Actualiza mi memoria: ahora cubro las regionales Valle y Antioquia.
```

```text
Olvida la memoria sobre la moneda, prefiero verlo sin convertir.
```

Retoma una conversación anterior:

```text
¿Recuerdas el análisis de captación por producto que hicimos antes? Retomémoslo y ahora desglósalo por regional.
```

---

## 8. Skills: automatizar análisis repetibles

📄 [Skills en Genie One](https://docs.databricks.com/aws/en/genie-one/skills).

Una **Skill** le enseña a Genie una tarea repetible con un formato fijo. La invocas con `/` y puedes compartirla con tu
equipo. En este repo hay 3 skills listas en [`skills/`](skills/).

La idea de esta sección es **ver la diferencia entre el antes y el después** de tener una skill: le pides lo mismo a
Genie con un prompt sencillo, pero el resultado cambia por completo una vez que existe la skill.

> ⚠️ Las skills son de **Genie One**, no del room de un Genie Space/Agent. Créalas desde el menú de Genie One.

### Paso 1 — Antes de la skill (prompt sencillo)

En un **New chat** de Genie One pide el briefing con una sola frase, sin dar instrucciones de formato:

```text
Dame un briefing ejecutivo del portafolio
```

Mira lo que trae: una respuesta correcta pero **básica y variable** —probablemente un par de cifras o una tabla—, sin
un formato ejecutivo fijo. Cada persona que pregunte así obtendrá algo distinto. Guarda esta respuesta para compararla.

### Paso 2 — Crea la skill

**Dónde están las skills.** En la navegación izquierda de Genie One verás varias opciones: **Agent**, **Discover**,
**My Stuff**, **Schedules** y **Customizations**. Las skills viven en **Customizations**.

**Opción 1 (la que usaremos) — crear la skill desde Genie:**

1. En la navegación izquierda abre **Customizations**.
2. Haz clic en **New**.
3. Elige crear la skill **desde Genie** (la otra opción del menú es *subirla desde tu computador*).
4. Describe la skill con este prompt:

```text
Crea una skill llamada "briefing-portafolio-360" que genere un briefing ejecutivo del portafolio del banco.
Debe incluir: (1) nº de clientes y saldo total de la cartera de crédito, (2) composición de la cartera por producto,
(3) índice de mora y distribución por calificación de riesgo, (4) saldo total de captación por producto (ahorros,
corriente, CDT), (5) las 3 regionales de mayor cartera y (6) 3 alertas accionables. Cifras en millones de COP y
preséntalo con títulos y viñetas.
```

Genie crea la skill y la guarda en `/Workspace/Users/{tu-correo}/.assistant/skills/`.

### Paso 3 — Después de la skill (mismo prompt sencillo, respuesta completa)

Ahora, en un **New chat**, haz **exactamente la misma pregunta sencilla** del Paso 1:

```text
Dame un briefing ejecutivo del portafolio
```

Esta vez Genie reconoce la skill y responde con el **briefing ejecutivo completo**: clientes y cartera, composición por
producto, índice de mora y calificación, captación por producto, top de regionales y alertas —con el mismo formato
siempre—. Mismo prompt sencillo, resultado muchísimo más rico y consistente. Esa es la diferencia que aporta la skill.

> 💡 También puedes invocarla de forma explícita escribiendo `/` y eligiendo `/briefing-portafolio-360`.

**Opción 2 — subir una skill ya preparada.** En el mismo **Customizations → New**, elige **subir desde el computador** y
sube una carpeta de [`skills/`](skills/) (por ejemplo `analisis-cartera-riesgo`). Útil si prefieres partir de una skill
lista. Luego invócala con `/`:

```text
/analisis-cartera-riesgo
```

```text
/perfil-cliente-360
```

> 💡 **Si tu workspace aún no tiene skills habilitadas**, no te detengas: pega el mismo texto del briefing como una
> pregunta normal (sin la parte "Crea una skill llamada…", empezando por "Dame un briefing ejecutivo…") y Genie lo
> genera al instante. Pierdes solo el poder invocarlo luego con `/`.

**Editar una skill:**

```text
Edita la skill briefing-portafolio-360 para que además compare el saldo de cartera de este corte con el corte anterior y marque los productos que crecieron.
```

**Compartir con el equipo:** en **Customizations**, selecciona la skill → **Share** → elige catálogo y esquema y
agrega usuarios/grupos. (Requiere los previews *Enhanced Unity AI Gateway* y *Unity Gateway skills in Genie*, que
habilita un admin; ver la [doc de Skills](https://docs.databricks.com/aws/en/genie-one/skills).)

---

## 9. Artefactos: resumen ejecutivo y presentación

📄 [Artifacts](https://docs.databricks.com/aws/en/genie-one/artifacts).

Un **artefacto** es una página visual que Genie arma con tus datos. Aquí creas dos cosas distintas: primero un
artefacto con el **resumen ejecutivo** y luego una **presentación** (deck de láminas).

> ⚠️ Artifacts está en **Beta**: un admin del workspace debe activarlo en **Previews**.

**a) Crear un artefacto con el resumen ejecutivo** — después de analizar el portafolio. Pídele un diseño profesional y
**filtros dinámicos** para que el comité pueda explorar la data en vivo:

```text
Crea un artefacto profesional de una página con el resumen ejecutivo del portafolio de este corte.
Incluye: KPIs principales arriba (saldo de cartera de crédito, saldo de captación, índice de mora, nº de clientes),
composición de la cartera por producto, cartera por regional, mix de captación y 3 recomendaciones accionables. Usa un
diseño limpio tipo dashboard, con tarjetas de KPIs, títulos claros y gráficos (barras y dona). Agrega filtros dinámicos
interactivos por regional y por producto que actualicen todos los gráficos y KPIs al seleccionarlos. Cifras en millones
de COP. Audiencia: comité directivo.
```

Ábrelo desde el hilo. Puedes editarlo (modos **View / Edit / Data**), probar los **filtros** de regional y producto, y
usar **Ask Genie** sobre cualquier gráfico o número. Si algún filtro o gráfico no sale como quieres, refínalo en el
mismo hilo, por ejemplo:

```text
Haz que el filtro de regional sea un menú desplegable y agrega un filtro por calificación de riesgo.
```

**b) Crear una presentación (slides)** — ya es algo diferente, un deck de láminas:

```text
Crea una presentación de 3 láminas sobre el portafolio: (1) cartera de crédito por producto y regional, (2) calidad de la cartera (índice de mora y calificación), (3) captación y clientes. Audiencia: comité directivo.
```

Refínala en el mismo hilo:

```text
Agrega una lámina con el saldo de captación por producto en un gráfico de barras.
```

Pregúntale a una lámina (**Ask Genie**): selecciona un gráfico y pega:

```text
¿Qué regional sube más respecto al promedio en esta lámina?
```

> ⚠️ Un artifact guarda una **instantánea** de los datos: quien pueda verlo ve esa data aunque no tenga acceso a las
> tablas de origen. Revisa con quién lo compartes.

---

## 10. Tareas programadas

📄 [Tareas programadas](https://docs.databricks.com/aws/en/genie-one/scheduled-tasks).

Una tarea programada corre sola a una hora y te manda el resultado por **correo** (con PDF) y como hilo de chat.

```text
Envíame cada lunes a las 7:00 a.m. (hora Bogotá) un briefing del portafolio: saldo de cartera de crédito por producto, índice de mora, saldo de captación por producto y las 3 regionales de mayor cartera. En millones de COP.
```

Si ya instalaste la skill, apóyate en ella:

```text
Programa /briefing-portafolio-360 para que corra todos los lunes a las 7:00 a.m. (hora Bogotá) y me lo envíe por correo.
```

Córrela en vivo para la demo (o desde **Schedules → Run now**):

```text
@briefing-portafolio-lunes córrelo ahora y muéstrame el resultado.
```

También puedes crearla manualmente en **Schedules → Create → Create manually** (Title, Instructions, Connections,
Schedule, Timezone).

---

## 11. Conectores (MCP), Genie Agent reutilizable y cierre

📄 [Conectar apps externas con MCP](https://docs.databricks.com/aws/en/genie-one/external-sources) ·
[Crear un Genie Agent desde un chat](https://docs.databricks.com/aws/en/genie-one/create-agent-from-chat).

**Conectar una app** (Slack, Gmail, Google Drive, Microsoft 365, Jira, GitHub…): en la home, ícono **+** de la barra →
**Connectors** → elige la app → **Sign in**. Luego:

```text
Usa Slack para publicar en el canal #comite-portafolio un resumen de 3 líneas del estado de la cartera y la captación de esta semana.
```

```text
Redacta un correo para el equipo de la regional Valle con las 3 alertas de cartera más importantes de este corte.
```

**Guardar el trabajo como un Genie Agent reutilizable:**

```text
Guarda este análisis de portafolio como un agente para poder reutilizarlo. Que incluya las definiciones de cartera de crédito, índice de mora, captación y el cruce de operaciones con sus cuotas.
```

**Cierre — lo que cada participante se lleva:** preguntar y verificar con citaciones; analizar cartera, riesgo,
captación, clientes y transaccionalidad sin SQL; *skills* para estandarizar reportes; artefactos y presentaciones para
comité; tareas automáticas por correo; y conectores para actuar en Slack/correo.

**Tarea para después:** (1) crea tu propia skill para el reporte que más repites, (2) prográmalo para que te llegue cada
semana, (3) comparte tu mejor skill con el equipo.

---

## 12. Estructura del repo

```
genie-one-workshop-hands-on/
├── README.md                             # este workshop completo, de arriba a abajo
├── notebooks/
│   └── generar_tablas_workshop.py        # crea y puebla las 10 tablas (entorno de ejemplo)
└── skills/
    ├── briefing-portafolio-360/SKILL.md  # briefing ejecutivo del portafolio
    ├── analisis-cartera-riesgo/SKILL.md  # cartera por producto, mora y calificación
    └── perfil-cliente-360/SKILL.md       # visión 360° de un cliente
```

Documentación de Genie One:
[Genie One](https://docs.databricks.com/aws/en/genie-one/) ·
[Chat](https://docs.databricks.com/aws/en/genie-one/chat) ·
[Skills](https://docs.databricks.com/aws/en/genie-one/skills) ·
[Scheduled tasks](https://docs.databricks.com/aws/en/genie-one/scheduled-tasks) ·
[Personalization](https://docs.databricks.com/aws/en/genie-one/personalization) ·
[Documents](https://docs.databricks.com/aws/en/genie-one/documents) ·
[Artifacts](https://docs.databricks.com/aws/en/genie-one/artifacts) ·
[MCP](https://docs.databricks.com/aws/en/genie-one/external-sources) ·
[Crear un Genie Agent](https://docs.databricks.com/aws/en/genie-one/create-agent-from-chat).

> Datos de ejemplo sintéticos. El esquema es real, para reproducir el workshop con datos propios.

# PROCESO — Armado mensual del Económico / P&L "Gold" desde el Mayor de Colppy

> Instructivo definitivo del método usado a partir del cierre de **Mayo 2026**.
> Objetivo: cargar el mes nuevo en la planilla maestra (`REAL-BDGT2026`), actualizar la
> hoja `Trazabilidad` y que el **Resultado Neto del Gold coincida exactamente con el neto
> del Mayor de Colppy** (diferencia ≤ $1).

---

## 0. Reglas de oro

1. **Origen Mayor.** Todo valor del Gold sale del Mayor de Colppy (o de la apertura de
   Frontier). Prohibido inventar o estimar. Si algo no surge del Mayor → frenar y preguntar.
2. **Cero movimientos fuera de sumatoria.** El 100% de los movimientos del mes tiene que
   quedar clasificado dentro de alguna fila. **Neto total del Mayor = Resultado Neto del Gold.**
3. **No tocar meses anteriores** ni el Budget sin autorización.
4. **Si aparece un código nuevo** que no está en la tabla de mapeo → frenar, avisar y esperar
   definición de a qué fila va.

---

## 1. Archivos de entrada (cada mes)

| Archivo | Para qué |
|---|---|
| **Mayor de Colppy del mes** (`.xls`) | Fuente de todos los valores. Trae todos los movimientos con Código / Subcuenta / Detalle / Débito / Crédito. |
| **Planilla maestra** (`.xlsx`) | Es la base. Se carga la columna del mes nuevo; NO se toca Budget ni meses anteriores. |
| **Apertura Frontier** (foto o tabla) | Solo si hace falta desglosar Comercialización. Normalmente ya viene abierta en el Mayor (asientos `CONST.PROV.COSTOS`). |

> El Mayor puede venir "acumulado" (todo el año). En ese caso **se filtra solo el mes que se
> está cerrando** (por fecha) antes de trabajar.

---

## 2. Estructura de la planilla maestra

Hoja principal: **`REAL-BDGT2026`**.

- **Columnas de meses REAL:** `I`=Ene, `J`=Feb, `K`=Mar, `L`=Abr, **`M`=May**, `N`=Jun … `T`=Dic.
  → Cada mes se carga en su columna. **Junio = columna N.**
- **Columna `V` = "Acum"** (año a la fecha) → `=SUM(I:<col del mes>)`. Se extiende un mes cada cierre.
- **Columnas `X`…`AI` = Budget 2026** (no se tocan). `AK` = Acum budget.
- **Filas de input** (líneas de negocio) = valores hardcodeados del mes.
- **Filas de subtotal / total** = fórmulas (`=SUM(...)`). Ver §7.

**Signos:**
- **Ingresos** → valor **positivo** (= Crédito − Débito del Mayor).
- **Egresos operativos** → valor **positivo** (= Débito − Crédito). Si un rubro da neto
  crédito (una reversión/reintegro, ej. JARIF), va **negativo**.
- **No Operativos** → el valor va con el signo que corresponde a la fórmula del Resultado:
  un **costo va positivo**, una **ganancia va negativa** (ver §6.7).

---

## 3. Paso a paso

1. **Filtrar el mes** en el Mayor y listar el 100% de los movimientos.
2. **Clasificar cada movimiento** a su fila según el mapeo (§5) y la metodología por rubro (§6).
3. **Verificar las alertas recurrentes** (§8).
4. **Calcular el neto por línea** (agrupando factura + reversión + constitución del mismo concepto).
5. **Cargar la columna del mes** en `REAL-BDGT2026` (solo filas de input).
6. **Ajustar fórmulas** que se corran / Acum / buscador (§7).
7. **Actualizar `Trazabilidad`** (§9).
8. **Verificación final** (§10): Resultado Neto = neto del Mayor (≤ $1).

---

## 4. Metodología general: "neto por línea"

Colppy trabaja con provisiones. Un mismo concepto suele tener 3 tipos de asiento en el mes:

- **Factura (FAV / Comp)** del período que se factura (suele ser el mes anterior).
- **Disolución / Reversión** de la provisión del mes anterior (revierte lo estimado).
- **Constitución** de la provisión del mes en curso (lo devengado del mes).

**El valor del Gold para esa línea = la SUMA NETA de esos movimientos** (Crédito − Débito para
ingresos; Débito − Crédito para egresos). Así el impacto real en el P&L del mes queda capturado
y el total siempre cierra contra el Mayor.

> Ejemplo (Bizland Original): facturas A1+A2+A3 + constitución del mes − reversión del mes anterior.

---

## 5. Mapeo Código Colppy → Fila del Gold

> Los números de fila son de referencia de la maestra actual; si se insertan filas, lo que manda
> es el **concepto**, no el número.

| Cód | Concepto Colppy | Fila / Rubro Gold |
|---|---|---|
| 5111 | Ingresos farmacias/labs/medicina | Ingresos (Farmalink F8-F17, Labs F21-F35, Obra Social F38) |
| 5112 | IQVIA | F26 IQVIA |
| 5612 | IIBB | F41 IIBB (contra-ingreso) |
| 5121 | Diferencia de cambio | Exchange rate differences (No Op) |
| 5122 / 5123 / 5126 / **5128** | Resultados financieros / tenencia / **intereses bancarios ganados** | **Financing activities** (No Op) |
| 5211 | Honorarios (Latorre / Padilla) | F123 Latorre · F124 Padilla |
| 5212 | Bapro / Indicom | F76 Bapro · F83 Indicom |
| 5213 | Atentus / LP&A / Bizland / CloudHesive / Nexsys | F60 · F62-63 · F88-90 · F74 · F65 |
| 5214 | Acriter Desarrollo / Reserv | F48 Acriter Dev · F49-53 Reserv |
| 5215 | Acriter Lic / BGH / Intertron / Anthropic / Adobe | F47 · F61 · F64 · F66 · F69 |
| 5216 | Logisis / Avanter Proyectos | F78 · F82 |
| 5218 | Alfabeta / Swhouse-TRX IQVIA | F59 Alfabeta · **F84 Swhouse y Farmacias** |
| 5219 | Serdata | F85 |
| 5220 | Comercialización tecnológicos (PAMI, Cloud, Netactis, Agencia, OSANA) | F158-F166 (ver §6.5) |
| 5221 | Comercialización gerenciamiento (PAMI) | **F158** (unido al PAMI) |
| 5312 | Edenor | F132 |
| 5314 | Metrotel (CPS) / Claro (AMX) | F133 · F135 |
| 5315 | Ageri | Ageri (puede ser negativo) |
| 5411 + 5412 | Sueldos + Cargas Sociales (asiento/SAC/Bonos/Vac) | F107 / F108 / F109 / F110 (**5411 y 5412 JUNTOS**) |
| 5415 | Estudio Contable | F95 |
| **5416** | **Impuesto Ley 25.413 (Débito y Crédito)** | **Impuesto al débito y al crédito** (costo operativo) |
| 5417 | ARAKIM / Banco CMF | F117 ARAKIM · Gastos Bancarios (No Op) |
| 5418 | Colppy / LSD / Argontech / ZHUO / Heuer / Insumos / Seccuracy | F97 · F101 · F136 · F138 · F149 · F137 · F141 |
| 5419 | Alquiler Grupo Doble M / Madison | F129 · F130 |
| 5420 | Meridional / Fed. Patronal / Zurich / Garantor | F94 · F134 · F122 · F147 |
| 5421 | Valenzuela | F150 |
| 5422 | Representación | F119 |
| 5423 | Refrigerios / Supermercado | F137 Insumos Varios |
| **5424** | **Cursos / Capacitación** | **F141 "Seccuracy"** (capacitación del personal) |
| 5425 | Tasas / ABL | F131 |
| 5426 | Impuesto a las ganancias | Income Tax (No Op) |
| 5427 | Honorarios legales (Barcia) | F98 Escribanía Barcia |
| 5428 | Barrere/Natalia (Doyharzabal) / Visma | F114 · F116 (**SEPARADAS**) |
| 5429 | Swiss Medical / OSDE | F111 · F112 |
| 5430 | Edenred | F115 |
| 5431 | Megah / JARIF | F120 · F121 |
| 5432 / 5433 | Rendiciones / Viáticos | F118 |
| 5435 | Tasa Seguridad e Higiene (TSH) | Other Taxes (No Op) |
| 5511 | Amortización notebooks | F139 |
| 5514 | Amortización Software (Acriter ABI) | F54 |
| 5515 | Gastos de Organización | F152 |
| 5516 | Servidores Lenovo | F71 |

---

## 6. Metodología por rubro (detalle fino)

### 6.1 Ingresos (5111 / 5112)
Neto por línea (§4). Cada cliente/servicio = factura del mes + disolución previsión mes anterior
+ constitución previsión del mes. El resultado incluye el pequeño ajuste del mes anterior.

- **Farmalink** se abre en 8 líneas (Prepagas, Apross, IOMA, Receta ×3, PAMI, PAMI Imposiciones).
- **Panalab tiene 2 líneas:** **Manual** (solo "Bonos de Descuento Manual") y **Digital**
  (**"Bonos Digitales" + las previsiones** de Panalab — disolución/constitución van a Digital).
- **IIBB (5612):** tomar el neto (Prov. del mes − Rev. mes anterior − DDJJ). Va en F41 negativo.

### 6.2 Desarrollo — Reserv (F49-F53)
- Neto real del mes de Reserv (5214, subcuenta Reserv) = reversión mes anterior − factura mes anterior
  − **constitución del mes**. **Lo que impacta es la constitución del mes** (lo demás se cancela).
- Se **distribuye** entre los 4 roles fijos (F49 .NET, F50 JAVA, F51 Q&A, F52 Analista) según sus
  pesos, y las **Horas** a F53 Variable.
- **Los valores pueden achicarse** si Reserv factura menos el mes — está bien, se mantiene el método.
- **Si un rol queda en 0** (ej. .NET en 0), **su monto se suma al JAVA** (F50).

### 6.3 Sueldos (5411 + 5412)
Siempre **asiento 5411 + asiento 5412 JUNTOS** en la misma fila. Separar por concepto:
Sueldos (F107), SAC (F108), Bonos/Gratificación (F109), Vacaciones (F110).

### 6.4 Bizland (5213)
- **F88 Original** = facturas TSA (A1+A2+A3) + constitución del mes − reversión mes anterior.
- **F89 Deveng 2025** = suma de los `DEVENG.AMORTIZ BZ … (P2025)`.
- **F90 Deveng 2026** = suma de los `DEVENG.AMORTIZ BZ … (P2026)`.

### 6.5 Comercialización (5220 / 5221) — apertura Frontier
Tomar el desglose de los asientos `CONST.PROV.COSTOS - <mes> - FRONTIER - …` del Mayor:
- **PAMI (5220) + PAMI (5221) UNIDOS** en **F158 Comercialización**.
- **OSANA → F166 Management** (solo OSANA).
- **CLOUD → CloudHesive** (usar el valor del Mayor, no el de la foto si difiere).
- **Dif TC CLOUD → suma al costo** de CloudHesive (no se netea).
- Netactis, Agencia Digital → sus líneas.
- El ajuste de reversión/factura del mes anterior se suma a **F158**.

### 6.6 Códigos nuevos ya definidos
| Código | Concepto | Dónde va |
|---|---|---|
| **5416** | Impuesto Ley 25.413 (Débito/Crédito) | Línea "Impuesto al débito y al crédito" (costo operativo) |
| **5128** | Intereses Bancarios Ganados | **Financing activities**, sumado como ganancia |
| **5424** | Cursos (ej. Platzi) | **F141 "Seccuracy"** (capacitación del personal) |

### 6.7 No Operativos — signos
La fórmula del Resultado **resta** cada línea de No Operativos. Por lo tanto:
- **Costo → valor positivo** (Gastos Bancarios, Exchange rate, Other Taxes, Income Tax cuando es cargo).
- **Ganancia → valor negativo** (Financing cuando es resultado positivo, Income Tax cuando es recupero).
  Ej.: Financing = −(resultados financieros + tenencia + intereses ganados).

---

## 7. Ajuste de fórmulas cuando se corren filas

Al cargar el mes o si se insertan filas, verificar que las fórmulas de la columna del mes
**espejen la columna del mes anterior** (mismos rangos, corridos una columna):

- Subtotales (`=SUM(...)`) de cada rubro.
- Total Egresos Operativos, Resultado Bruto, Total Otros Egresos, Total de Egresos.
- **Acum (col V):** extender de `=SUM(I:L)` a `=SUM(I:<mes>)` y renombrar el rótulo "Acum <mes>".
- **Acum Budget (col AK):** extender a la columna del mes.
- **IIBB:** cargar el valor real del Mayor (no dejar la fórmula estimada `=-M40*%`).
- **Buscador de Trazabilidad (celda E4):** agregar el mes nuevo al mapeo mes→columna
  (`IF(E3="<Mes>", INDEX('REAL-BDGT2026'!<col>:<col>, B3), …)`).

---

## 8. Alertas recurrentes (chequear todos los meses)

1. **Astrazeneca:** si hay 2 facturas en un mes, cargar solo 1 (la otra pasa al mes siguiente).
2. **Sueldos:** 5411 **+** 5412 juntos (nunca solo 5411).
3. **Barrere/Natalia (F114) vs Visma (F116):** SEPARADAS (5428 tiene 2 movimientos distintos).
4. **Latorre (F123) / Padilla (F124) / Heuer (F149):** tres filas distintas.
5. **Heuer:** si hay reimputación 5211↔5418, va el neto.
6. **Other Taxes (5435):** neto completo (Prov + Rev + DDJJ), no solo la provisión.
7. **Fed. Patronal:** solo endosos. **La Meridional:** solo diferencia de cotización.
8. **Insumos Varios (F137):** 5423 + 5316 + 5418 sin subcuenta específica.
9. **IIBB:** tomar Prov./DDJJ del mes.
10. **Ageri:** puede ser negativo.
11. **Bizland Deveng 2026:** solo los `DEVENG … (P2026)`.
12. **Reserv:** valores pueden achicarse; si un rol = 0, su monto pasa a JAVA.
13. **Panalab:** las previsiones van a la línea **Digital**.
14. **Alfabeta:** las facturas que dicen **"TRX IQVIA"** NO van a Alfabeta → van a **F84 Swhouse y Farmacias**. En Alfabeta solo queda "Serv. Manual Farmacéutico".
15. **5128 Intereses ganados → Financing** (no Interest).
16. **Comercialización:** PAMI (5220+5221) unido; OSANA → Management; CLOUD al valor del Mayor.

---

## 9. Hoja Trazabilidad

Por cada fila del Gold, listar todos los movimientos del Mayor de ese concepto y cerrar con una
fila **TOTAL**:

- Columnas: **A** Mes · **B** Fila · **C** Concepto · **D** Cód (o "TOTAL") · **E** Subcuenta ·
  **F** Detalle · **G** Débito · **H** Crédito · **I** Neto Mayor (Déb−Créd) · **J** Valor Gold ·
  **K** Diferencia.
- **Formato (espejar el mes anterior):** movimientos en verde claro; fila TOTAL en azul con texto
  blanco en negrita; celda **K (Diferencia)** en **verde 🟢 si cierra**, **rojo 🔴 si no**.
- **K = 0** cuando el neto del Mayor coincide con el Valor Gold cargado.
- Agregar el mes nuevo al **dropdown del buscador** (celda E3).

---

## 10. Verificación final (obligatoria)

- Subtotales y totales recalculados sin errores.
- Todas las filas TOTAL de Trazabilidad del mes en **🟢** (diferencia ≤ $1).
- **Resultado Neto del Gold = neto total del Mayor de Colppy** (Ingresos Netos − Total de Egresos).
- Diferencia objetivo: **≤ $1** (idealmente $0).
- Confirmar que se preservaron gráficos y demás hojas.

---

## 11. Aviso por mail

El proceso se enmarca entre dos avisos por correo:

- **Aviso de INICIO — "Mayor listo".** El disparador del cierre es el mail (típicamente de quien
  exporta desde Colppy, ej. Silvina) avisando que **el Mayor del mes ya está exportado y listo**.
  Recién con ese aviso se arranca el armado. Si durante el cierre el Mayor se vuelve a exportar
  (por ejemplo por el asiento de impuestos), llega un nuevo aviso → **rehacer con la última versión**.

- **Aviso de CIERRE — "mes cargado y conciliado".** Al terminar, se envía un mail confirmando que
  el Económico / P&L del mes quedó **cargado, con la Trazabilidad actualizada y el Resultado Neto
  conciliado contra el Mayor** (diferencia ≤ $1). El mail debería incluir, como mínimo:
  - Mes cerrado y fecha del Mayor usado.
  - **Resultado Neto del mes** y confirmación de diferencia $0 (o ≤ $1).
  - Novedades del mes (códigos nuevos, líneas que se movieron, valores editoriales si los hubo).
  - Puntos pendientes de confirmación, si quedara alguno.

> Este aviso de cierre se puede **automatizar** (redactar y enviar el mail al terminar el armado)
> a la lista que definan. Definir destinatarios y asunto estándar.

---

## 12. Aprendizajes incorporados en el cierre de Mayo 2026

- Panalab Digital absorbe las previsiones de Panalab.
- Las TRX IQVIA facturadas por Alfabeta van a Swhouse (F84), no a Alfabeta.
- Intereses bancarios ganados (5128) van a Financing como ganancia.
- Reserv: si .NET queda en 0, su monto va a JAVA.
- Códigos nuevos ubicados: 5416 (Imp. Déb/Créd, costo operativo), 5424 (capacitación → Seccuracy).
- Comercialización: PAMI unido en F158, OSANA solo en Management.
- El cierre de impuestos (Provisión IG 5426 e IIBB/TSH) suele llegar en una actualización posterior
  del Mayor: revisar si el Mayor se re-exportó antes de dar por cerrado el mes.

# PROCESO — Armado mensual Gold Económico P&L

> Documento de método para que cualquier sesión pueda cerrar un mes en una sola pasada,
> replicando exactamente cómo se hizo Mayo 2026.

## Archivo maestro

- **`maestra/Economico y P&L 2026 - CLAUDE (MAESTRA).xlsx`** — última versión cerrada (incluye hasta **Mayo 2026**).
- Cada mes se carga la columna nueva sobre ESTA maestra y se vuelve a guardar acá (commit).
- **NO** tocar Budget (columnas X→AK) ni meses anteriores sin autorización.
- Hoja principal: **`REAL-BDGT2026`**. Segunda hoja obligatoria: **`Trazabilidad`**.

## Reglas de oro

1. **Origen Mayor Colppy:** todo valor del Gold sale del Mayor (o de la apertura Frontier). Prohibido inventar/estimar. Código nuevo ⇒ frenar y preguntar.
2. **Cero movimientos fuera de sumatoria:** el 100% de los movimientos del Mayor debe quedar dentro de algún subtotal. Si no sé dónde va → fila "A revisar".
3. **Validación de cierre:** `Resultado Neto (R191) = neto del Mayor` (diferencia ≤ $1). El neto del Mayor = Σ(Crédito − Débito) de TODOS los movimientos del mes.

## Insumos cada mes

1. **Mayor de Colppy** del mes (`.xls`). Ojo: el export suele venir acumulado (Nov-25 en adelante) → **filtrar solo el mes a cerrar** por fecha.
2. La **apertura de Comercialización Frontier** (foto/planilla) ya viene abierta en el Mayor por concepto (líneas `CONST.PROV.COSTOS` de 5220/5221); no hace falta archivo aparte.

## Columna por mes (hoja REAL-BDGT2026)

| Mes | Col | Mes | Col |
|---|---|---|---|
| Ene | I | Jul | O |
| Feb | J | Ago | P |
| Mar | K | Sep | Q |
| **Abr** | **L** | Oct | R |
| **May** | **M** | Nov | S |
| **Jun** | **N** ← próximo | Dic | T |

La columna **V** es el acumulado YTD (`=SUM(I:<últ mes>)`); al cerrar un mes hay que **extender el rango** hasta la columna nueva y relabelar `V3` ("Acum <mes>"). El budget acumulado está en **AK** (`=SUM(X:AA...)`).

## Estructura de filas (layout FINAL, post-Mayo)

> Importante: en la versión final el usuario agregó filas espaciadoras en No Operativos,
> así que los totales se corrieron. Estos son los números REALES vigentes:

### Ingresos
- R8-R17 Farmacias (Farmalink Prepagas/Apross/IOMA/Receta×3/PAMI/PAMI Imposic/Presentac Digit, Pcia ART)
- R21-R35 Laboratorios (Astrazeneca, Avanter, Bayer, Ceoderma, **IQVIA=R26 (cod 5112)**, MaxVision, **Panalab Manual=R28 / Panalab Digital=R29**, Sidus Dermo, Sidus SA, Unyc, Healthcare, Colgate, Lazar)
- R38 Obra Social
- **R40 Subtotal Ingresos** = M37+M20+M7
- **R41 IIBB** (cod 5612) — cargar valor real (hardcode, negativo)
- **R42 Total Ingresos Netos** = SUM(M40:M41)

### Egresos operativos (subtotales)
- R46 Desarrollo `SUM(47:56)` · R58 Plataforma `SUM(59:69)` · R70 Servidores `SUM(71:72)` · R73 Cloudehesive `SUM(74)` · R75 Soporte `SUM(76:80)` · R81 Proyectos `SUM(82:86)` · R87 BZ `SUM(88:91)` · R93 Admin/Legales `SUM(94:102)` · R106 Personal `SUM(107:124)` · R125 Personal Extraord `SUM(126:127)` · R128 Oficina `SUM(129:150)` · R151 Organización `=M152` · R154 Imp DyC `=M155` · R157 Otros Gastos/Comercialización `SUM(158:166)` · R168 Riesgo `=M169`
- **R171 Total Egresos Operativos** = M128+M106+M93+M87+M81+M75+M58+M46+M154+M157+M73+M151+M70+M168+M125
- **R173 Resultado (Bruto)** = M42−M171

### No operativos (con filas espaciadoras en blanco entre cada uno)
- R176 Gastos Bancarios (other income) · R178 Exchange rate (5121) · R180 Financing activities (5122/5123/**5128**) · R182 Interest (5126/5711) · R184 Other Taxes (5435) · R186 Income Tax (5426)
- **R187 Total de Otros Egresos** = M176+M178+M180+M182+M184+M186
- **R189 Total de Egresos** = M187+M171
- **R191 Resultado (NETO)** = M173−M176−M178−M180−M182−M184−M186  ← debe igualar el neto del Mayor

## Mapeo Código Colppy → fila Gold

| Cod | Concepto | Fila |
|---|---|---|
| 5111 | Ingresos farmacias/labs/medicina | R8–R38 (por línea) |
| 5112 | IQVIA | R26 |
| 5121 | Exchange Rate | R178 |
| 5122/5123/**5128** | Financing activities | R180 |
| 5126/5711 | Interest | R182 |
| 5211 | Latorre R123 / Padilla R124 (Heuer suele venir por 5418→R149) | |
| 5212 | Bapro R76 / Indicom R83 | |
| 5213 | Atentus R60 · LP&A R62-63 · Cloudehesive R74 · Bizland R88(orig)/R89(deveng25)/R90(deveng26) · Nexsys R65 | |
| 5214 | Acriter Dev R48 · Reserv R49-R53 | |
| 5215 | Acriter Lic R47 · BGH R61 · Intertron R64 · Claude/Anthropic R66 · Adobe R69 | |
| 5216 | Logisis R78 · Avanter Proy R82 | |
| 5218 | Alfabeta (solo manual farmacéutico) R59 · Swhouse y Farmacias (incl **TRX IQVIA**) R84 | |
| 5219 | Serdata R85 | |
| 5220/5221 | Comercialización R158-R166 (ver abajo) | |
| 5312 | Edenor R132 | |
| 5314 | Metrotel(CPS) R133 · Claro(AMX) R135 | |
| 5315 | Ageri R86 (puede ser negativo) | |
| 5411+5412 | Sueldos R107 · SAC R108 · Bonos/Gratif R109 · Vacaciones R110 (cada uno = asiento 5411+5412 juntos) | |
| 5415 | Estudio Contable R95 (Victor Romero) | |
| **5416** | Impuesto al débito y crédito | **R155** |
| 5417 | ARAKIM R117 · Banco CMF R176 | |
| 5418 | Colppy R97 · LSD R101 · Argontech R136 · ZHUO R138 · Heuer R149 · Insumos Varios R137 · **Seccuracy/capacitación R141** | |
| 5419 | Grupo Doble M R129 · Madison R130 | |
| 5420 | Meridional R94 · Fed.Patronal R134 · Zurich R122 · Garantor R147 | |
| 5421 | Valenzuela R150 | |
| 5422 | Representación R119 | |
| 5423 | Insumos Varios R137 | |
| **5424** | Cursos / capacitación personal | **R141 (Seccuracy)** |
| 5425/5436 | ABL/ARBA R131 | |
| 5426 | Income Tax R186 | |
| 5427 | Escribania Barcia/Arronda R98 (legal) | |
| 5428 | Barrere/Natalia R114 · Visma R116 (SEPARADOS) | |
| 5429 | Swiss Medical R111 · OSDE R112 | |
| 5430 | Edenred R115 | |
| 5431 | Megah R120 · JARIF R121 | |
| 5432/5433 | Rendiciones R118 | |
| 5435 | Other Taxes R184 (neto completo: Prov+Rev+DDJJ) | |
| 5511 | Notebooks amort R139 | |
| 5514 | Amort ABI R54 | |
| 5515 | Gastos Organización R152 | |
| 5516 | Servidores Lenovo R71 | |
| 5612 | IIBB R41 | |

## Comercialización (Frontier 5220/5221)

Tomar las líneas `CONST.PROV.COSTOS - <mes> - FRONTIER - ...` del Mayor (+ ajuste reversión/factura del mes anterior). Mapeo a:
- **R158 Comercialización (PAMI)** = PAMI de 5220 **+ PAMI de 5221 (unidas)** + ajuste mes anterior
- R159/R160/R161/R162 **Cloud Hesive** (CLOUD a valor Mayor, HS adicionales, Dif TC suma al costo, etc.)
- R163 Netactis (Soporte) · R164 Netactis (Antivirus, si entra Trend Micro)
- R165 Agencia Digital
- **R166 Management (OSANA)** = OSANA de 5220 (NO va con PAMI)

## Alertas recurrentes (verificar cada mes)

1. **Astrazeneca**: si hay 2 facturas, cargar 1, la otra pasa.
2. **Sueldos R107** = asiento 5411 **+** 5412 juntos.
3. **Barrere R114 vs Visma R116**: SEPARADOS (5428 tiene 2 movs).
4. **Latorre R123 / Padilla R124 / Heuer R149**: tres filas distintas. Padilla: su reversión de mes anterior se cancela.
5. **Other Taxes R184**: neto completo 5435 (Prov + Rev + DDJJ).
6. **IIBB R41**: tomar Prov DDJJ del mes (neto 5612).
7. **Ageri R86**: puede ser negativo.
8. **Bizland**: R88 original (facturas + const − reversión) · R89 deveng 2025 (fijo) · R90 deveng 2026 (líneas P2026 del mes).
9. **Reserv R49-R53**: usar el devengado REAL del mes (no hardcodes). RRHH prorrateado entre los 4 roles por sus pesos; Horas → R53. **Aprendizaje May: si un rol queda en 0 (.NET), su monto se suma al JAVA (R50).**
10. **Income Tax / Other Taxes**: el cierre impositivo (Prov. IG, Prov./Rev. TSH) suele aparecer en un Mayor actualizado posterior — revisar versión más nueva del Mayor.

## Aprendizajes de Mayo 2026 (aplicar siempre)

- **Panalab**: R28 = solo "Bonos de Descuento Manual"; **R29 = Bonos Digitales + las previsiones (disolución/constitución) de Panalab**.
- **Alfabeta**: las 2 facturas "TRX IQVIA" NO van a Alfabeta (R59) → van a **Swhouse y Farmacias (R84)**. R59 solo "SERV.MANUAL FARMAC".
- **Intereses Bancarios Ganados (5128)**: van a **Financing activities (R180)** como ganancia (se suma al financiero, R182 Interest queda 0).
- **Reserv .NET en 0** → su importe se suma a JAVA.
- **Códigos nuevos confirmados**: 5416 → R155 (Imp Déb/Créd) · 5424 → R141 (Seccuracy, capacitación) · 5128 → R180 (Financing).

## Método de armado (paso a paso)

1. **Parsear el Mayor** (`xlrd` para `.xls`), filtrar solo el mes a cerrar.
2. **Clasificar el 100%** de los movimientos a su fila (ver mapeo). Agrupar neto = Σ(Crédito − Débito) por fila.
3. **Cargar columna del mes** (Jun = N):
   - Ingresos: valor = `neto (cred−deb)` (positivo).
   - Egresos (operativos y no operativos): valor = `−neto` (= deb−cred); queda positivo si es costo, negativo si es un crédito/ganancia (ej. JARIF, Financing, Income Tax recovery).
   - IIBB R41: valor real negativo (hardcode, reemplaza la fórmula `=-M40*M6`).
   - Reserv: prorrateo exacto (residuo en R52 para que sume exacto).
4. **Respetar las fórmulas existentes** de subtotales/totales. Si al insertar/correr filas alguna fórmula de la columna nueva queda desalineada respecto de la de Abril/Mayo, **espejarla**.
5. **Extender el Acum (V)** hasta la columna del mes y relabelar `V3`.
6. **Trazabilidad** (hoja 2): agregar, por cada fila Gold, sus movimientos del Mayor (Mes/Fila/Concepto/Cód/Subcuenta/Detalle/Débito/Crédito/Neto) + una fila **TOTAL** con `Valor Gold` y `Diferencia`. Semáforo: verde si |dif|≤$1, rojo si no. **Copiar el formato de las filas de Abril** (movimiento = verde claro `FFE2EFDA`; TOTAL = azul `FF2E75B6` texto blanco negrita; celda Diferencia verde `FF92D050`). Agregar el mes al dropdown de `E3` y a la fórmula del buscador `E4`.
7. **Copiar el formato** de la columna del mes anterior a la nueva (mismo number_format, etc.).
8. **Verificación final**: `R191 Resultado Neto = neto del Mayor` (≤$1). Trazabilidad sin rojos. Charts preservados (hoja "Info para Gráficos").

## Notas técnicas

- Editar con **openpyxl** (`data_only=False` para conservar fórmulas). Conserva las 28 hojas y los 2 gráficos; igual conviene una mirada en Excel.
- Para leer valores ya calculados, abrir con `data_only=True` (usa el caché de la última vez que se guardó en Excel).
- El `.xls` viejo de Colppy requiere `xlrd`; los `.xlsx`, `openpyxl`.

## Historial de cierres

| Mes | Resultado Neto | Mayor (fecha export) |
|---|---|---|
| May-26 | $1.107.263.377,02 | Mayor al 12/06/2026 |

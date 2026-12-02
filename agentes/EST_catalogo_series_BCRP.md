# EST · Catálogo de series BCRPData y recetario de acceso
Archivo de apoyo de EST. Se lee solo cuando EST está convocado y necesita un dato.

Estado de este catálogo: cada código de las tablas apareció con su descripción en los listados oficiales de BCRPData (búsqueda del 2026-12-01). No contiene valores, solo códigos. Antes de usar una serie, EST confirma en la página de la serie su fecha de última actualización y que no figure como "(descontinuada)". Si un código no devuelve la serie esperada, no lo "arregla" por memoria: busca el código correcto en el buscador de BCRPData y lo reporta.

## 1. Cómo se accede (en orden de preferencia)
1. Páginas de resultados de BCRPData, que sí suelen leerse por búsqueda o fetch web:
   - `https://estadisticas.bcrp.gob.pe/estadisticas/series/mensuales/resultados/CÓDIGO/html`
   - con rango: `.../resultados/CÓDIGO/html/2024-12/2025-7/` (mensuales) y `.../diarias/resultados/CÓDIGO/html/2026-10-12/2026-10-21/` (diarias).
   - La carpeta cambia con la frecuencia (diarias, mensuales, trimestrales, anuales).
2. API oficial (GET): `https://estadisticas.bcrp.gob.pe/estadisticas/series/api/[códigos]/[formato]/[periodo inicial]/[periodo final]/[idioma]`
   - Entre 1 y 10 códigos separados por guion, todos de la misma frecuencia (si se mezclan, se toma la frecuencia de la primera).
   - Formatos: html (por defecto), xls, xml, json, jsonp, txt, csv. Idioma: esp (por defecto) o ing.
   - Si se omiten los periodos, devuelve los datos más recientes; definir siempre el rango para no recibir solo lo último sin querer.
   - Ejemplo de la documentación del BCRP: `.../api/PN01288PM-PN01289PM/txt/2013-1/2016-9`.
   - Limitación observada: en algunos entornos el fetch web no puede leer la API (bloqueo por robots.txt o red). Si falla, no insistir: pasar a 1 o 3.
3. Archivo del usuario: pedirle que descargue la serie desde BCRPData (formato CSV o XLS) o la Nota Semanal y la suba al chat. Es la vía más segura cuando 1 y 2 fallan.
4. Si solo hay fragmentos de búsqueda (tablas cortadas o incompletas), EST lo declara: "dato parcial, falta confirmar último valor y periodo", y no completa la serie.

Siempre registrar: código, nombre exacto de la serie, periodo de referencia, fecha de última actualización y si el dato es preliminar.

## 2. Series (códigos verificados en listados BCRPData)

### Tipo de cambio y sector externo
| Código | Serie | Frec. |
|---|---|---|
| PD04637PD | TC interbancario (S/ por US$) – compra | diaria |
| PD04638PD | TC interbancario (S/ por US$) – venta | diaria |
| PN01206PM | TC interbancario – venta, promedio del periodo | mensual |
| PN01215PM | TC interbancario – venta, fin de periodo | mensual |
| PD04650MD | Reservas internacionales netas (millones US$) | diaria |
| PN00027MM | Reservas internacionales netas (millones US$) | mensual |
| PD04649MD | Posición de cambio (millones US$) | diaria |
| PN06483IM | Posición de cambio (millones US$) | mensual |
| PD37515TD / PD37516TD | Operaciones cambiarias del BCRP al contado: compras / ventas (millones US$) | diaria |
| PD37521TD / PD37523TD | Swaps cambiarios del BCRP: venta pactado / compra pactado | diaria |
| PD04699XD, PD04700XD | Dólar por euro, euro por dólar | diaria |

### Política monetaria y tasas
| Código | Serie | Frec. |
|---|---|---|
| PD12301MD | Tasa de referencia de la política monetaria | diaria |
| PD04722MM | Tasa de referencia de la política monetaria | mensual |
| PD04723MM / PD04724MM | Tasa créditos de regulación monetaria en MN / depósitos overnight en MN | mensual |
| PN07819NM | Tasa interbancaria promedio | mensual |
| PN07807NM | Tasas activas bancarias en MN – TAMN | mensual |
| PN07827NM | Tasas activas bancarias en ME – TAMEX | mensual |
| PN07848NM / PN07857NM | Tasa activa bancaria hipotecaria: MN / ME | mensual |
| PD04719XD | Bonos del Tesoro EE. UU. a 10 años (%) | diaria |
| PD04718XD / PD04720XD | Bonos del Tesoro EE. UU. a 5 años / 30 años (%) | diaria |

### Riesgo país
| Código | Serie | Frec. |
|---|---|---|
| PD04709XD | Spread EMBIG Perú (pbs) | diaria |
| PD43663XD | Spread EMBIG Perú (pbs), aparece en un listado distinto con inicio 2016 | diaria |
| PN01129XM | Diferencial EMBIG Perú | mensual |
| PD04708XD | Spread EMBIG América Latina (pbs) | diaria |
Nota: hay dos códigos diarios de EMBIG Perú. EST revisa en los metadatos cuál es el vigente y cuál tiene la última fecha más reciente antes de usarlo, y lo declara.

### Precios y expectativas
| Código | Serie | Frec. |
|---|---|---|
| PN01271PM | IPC Lima Metropolitana, var% mensual | mensual |
| PN01272PM | IPC, var% acumulada | mensual |
| PN01273PM | IPC, var% 12 meses | mensual |
| PN01277PM | IPC sin alimentos y energía, var% 12 meses | mensual |
| PN01279PM | IPC subyacente, var% 12 meses | mensual |
| PN01278PM | IPC subyacente, var% mensual | mensual |
| PN38705PM | Índice de precios Lima Metropolitana (Dic. 2021 = 100) | mensual |
Advertencia: las series con base 2009 (PN01270PM, PN01288PM, PN01289PM, PN01290PM, entre otras) figuran como descontinuadas hasta dic. 2021. No usarlas para dato actual.

### Actividad (INEI vía BCRPData)
| Código | Serie | Frec. |
|---|---|---|
| PN01728AM | PBI, var% interanual | mensual |
| PN01724AM | PBI Construcción, var% interanual | mensual |
| PN01731AM | PBI desestacionalizado, var% mensual | mensual |
| PN01770AM | PBI (índice 2007 = 100) | mensual |
| PN01766AM | Construcción (índice 2007 = 100) | mensual |
| PN02504AQ | PBI Construcción, var% interanual | trimestral |
| PM04979AA | PBI Construcción, var% interanual | anual |
| PD37967GM | Consumo interno de cemento, var% 12 meses | mensual |
| PD39775AM | Índice de expectativas de la economía a 12 meses – Construcción | mensual |
| PD39777AM | Índice de producción respecto al mes anterior – Construcción | mensual |
| PD39778AM | Índice de ventas respecto al mes anterior – Construcción | mensual |

### Crédito
| Código | Serie | Frec. |
|---|---|---|
| PN00552MM | Crédito de empresas bancarias al sector privado | mensual |
| PN00553MM / PN00554MM | Crédito bancario al sector privado en MN: var% mensual / var% 12 meses | mensual |
Nota: la dolarización, la morosidad, la cartera de alto riesgo y el crédito hipotecario por moneda no están verificados en este catálogo; EST los busca en BCRPData o en la SBS y registra la fuente.

### Materias primas
| Código | Serie | Frec. |
|---|---|---|
| PD04701XD | Cobre (Londres, cUS$ por libra) | diaria |
| PN01652XM | Cobre LME (cUS$ por libra), promedio del periodo | mensual |
| PN01654XM | Oro LME (US$ por onza troy), promedio del periodo | mensual |
| PM05568XA / PM05570XA | Cobre LME / Oro LBMA, promedio anual | anual |

## 3. Lo que este catálogo no cubre (EST lo busca y lo cita)
- Curva soberana en soles y rendimiento de bonos globales: MEF, BCRP (Nota Semanal) o proveedor de mercado.
- CDS soberano de Perú: proveedor de mercado.
- Índice de precios de departamentos y ratio precio/alquiler del BCRP, ventas y stock de vivienda: BCRP (Reporte de Estabilidad Financiera) y CAPECO/ASEI/Tinsa.
- Morosidad, cartera de alto riesgo y colocaciones MIVIVIENDA: SBS y Fondo MIVIVIENDA.
- Encuesta de Expectativas Macroeconómicas: sección "Encuesta de Expectativas" de BCRPData.
- Alertas de El Niño/La Niña: comunicados del ENFEN.

## 4. INEI
No se encontró una API oficial de series económicas. Ruta práctica: (a) tomar IPC y PBI desde BCRPData, donde la propia página cita al INEI como fuente de las series de precios; (b) leer los informes técnicos mensuales del INEI para detalle y metodología; (c) para encuestas y censos, usar la descarga de bases de datos y microdatos del portal del INEI (ENAHO y otras), que es descarga de archivos, no consulta de series.

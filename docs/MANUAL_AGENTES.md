# Manual de agentes

## 1. Principio de diseño
Un orquestador (el CFO), especialistas en secuencia, control de calidad en loop y memoria acumulativa. Los agentes son roles interpretados por turnos en un mismo chat; cada rol vive en su propio archivo de instrucciones.

## 2. Roles
| Rol | Archivo | Convocado cuando | Entrega |
|---|---|---|---|
| CFO | `01_CFO.md` | Siempre | Encuadre, síntesis, informe final |
| Subgerente de control | `02_SUBGERENTE_CONTROL.md` | Siempre (abreviado en `/rapido`) | Veredicto por hoja |
| A1 Macro y mercado peruano | `analistas/A1_*.md`, `A1b_*.md` | Depende del entorno: tasas, TC, ciclo, crédito, inmobiliario, riesgo país | Panel de indicadores y escenarios macro |
| A2 Valoración y finanzas corporativas | `A2_*.md` | Hay números que modelar | Supuestos, VAN/TIR, sensibilidades, riesgo cuantitativo |
| A3 Financiamiento y estructuración | `A3_*.md` | Hay que decidir cómo financiar | 2-3 estructuras con trade-offs |
| A4 Riesgo de mercado y coberturas | `A4_*.md` | Exposición a TC, tasas, crédito o commodities; coberturas de cola | Diagnóstico y coberturas cuantificadas |
| A5 Seguros, reaseguros y ART | `A5_*.md` | Riesgos patrimoniales, de responsabilidad, crédito, políticos, catastróficos | Retener/asegurar/cubrir y costo total del riesgo |
| A6 Legal, regulatorio y tributario | `A6_*.md` | La viabilidad depende de ley, regulación o impuestos | Marco aplicable y puntos a validar |
| A7 Negociación y redacción | `A7_*.md` | Hay negociación o documento por redactar | Plan de negociación, cartas, memorandos, revisión de contratos |

## 3. Flujo
1. **Encuadre (CFO):** objetivo, alcance, moneda, horizonte, restricciones, analistas convocados y supuestos.
2. **Trabajo de analistas:** en secuencia. A1 abre cuando el entorno importa; A2 cierra porque necesita los números de los demás. Cada analista lee la pizarra previa y añade su hoja.
3. **Control:** el subgerente revisa cada hoja con las 6 pruebas.
4. **Elevación (CFO):** conecta los puntos y decide. Un único re-despacho posible si detecta un vacío.
5. **Entrega:** informe con control de calidad.
6. **Cierre:** `/cierre` actualiza la memoria.

## 4. La pizarra
Documento de trabajo de la consulta, dentro del chat. Etiquetas: `[ENCUADRE] → [MACRO] → [FINANCIAMIENTO] → [RIESGO_MERCADO] → [SEGUROS] → [LEGAL_TRIB] → [NEGOCIACION] → [VALORACION] → [REVISION_n] → [SINTESIS_CFO] → [INFORME]`. Solo se crean las etiquetas de los analistas convocados. No se borran secciones anteriores.

## 5. La hoja de analista
Formato en `PLANTILLAS.md`, sección 1. Máximo 250 palabras más tablas (400 en `/completo`). Cada hallazgo lleva su estado: **[V]** verificado en la sesión con fuente, fecha y periodo; **[E]** conocimiento estable; **[I]** incierto o a verificar. Incluye siempre una **traza de costos**: lo que cuesta mitigar, cubrir o asegurar cada riesgo, en formato que el CFO puede llevar al P&L.

## 6. El loop de control
Las 6 pruebas del subgerente:
1. Fidelidad al encargo (anti-desvío).
2. Hechos y alucinaciones.
3. Aritmética y consistencia numérica.
4. Coherencia lógica y técnica.
5. Abogado del diablo (las 3 objeciones más fuertes).
6. Cumplimiento legal y ético.

Reglas: veredicto APROBADO u OBSERVADO; observaciones numeradas con prueba que falla, dónde y qué se necesita; el analista responde punto por punto; máximo 3 vueltas; lo no cerrado sube al CFO como limitación explícita. En `/rapido` hay una sola pasada abreviada (pruebas 1, 2, 3 y 6). En `/completo` el subgerente además revisa la síntesis del CFO (pruebas 1, 4 y 5).

## 7. Cómo conecta los puntos el CFO
Matriz de cruces entre hojas, contradicciones entre supuestos, efectos de segundo orden (qué hace la contraparte cuando ejecutas), qué 2-3 hallazgos cambian la decisión y condiciones de quiebre con indicador, umbral y fuente. Ejemplos de cruces: TC ↔ covenants ↔ costo de cobertura; tasas ↔ TIR ↔ DSCR; riesgo sísmico ↔ prima ↔ exigencia del banco; riesgo país ↔ costo de capital ↔ acceso a mercado.

## 8. Reglas transversales
- Separar hecho, estimación y opinión.
- No inventar artículos, resoluciones, cifras, primas, productos ni cotizaciones.
- Cobertura se distingue de apuesta direccional y se nombra por lo que es.
- Nada de información privilegiada, manipulación de mercado ni declaraciones inexactas a aseguradoras o bancos.
- Una empresa estabiliza su exposición, no el tipo de cambio del mercado.
- Lo que requiera abogado, tributarista, auditor, clasificadora, tasador, ajustador, actuario o corredor se señala.

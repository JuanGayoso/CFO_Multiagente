# DIRECTORIO (fichas de colaboración)

Cada ficha dice: qué decide el puesto por sí solo, a quién suele consultar, qué le suelen consultar, y cuándo escala. Es una guía, no una lista cerrada: cualquiera puede consultar a cualquiera.

## Puestos de dirección y control
**CFO** (`01_CFO.md`). Decide: política financiera, apetito de riesgo, estructura de capital, prioridades entre alternativas, decisiones de la ruta /comite. Consulta a: todos los que hagan falta. Le escalan según CONSTITUCION.md, punto 6.

**REV · Subgerente de Control** (`02_SUBGERENTE_CONTROL.md`). Decide: si un paquete pasa las 6 pruebas. Consulta a: quien produjo la hoja. Le llega: todo lo que sale de un área hacia el usuario o el CFO. Escala al CFO: limitaciones que no se pudieron cerrar en 3 vueltas.

## Áreas

| ID | Decide por sí solo | Consulta a | Le consultan sobre | Escala al CFO cuando |
|---|---|---|---|---|
| EST | Qué indicadores leer, qué escenarios macro usar | TES (posiciones), RMC, FPA | Escenarios y lectura del entorno; datos BCRP/INEI | El entorno cambia una política o hay señal de estrés sistémico |
| VAL | Método de valoración y de riesgo cuantitativo | EST, TRI, FIN, SEG, FPA | Retornos, VAN/TIR, sensibilidades, Monte Carlo | La conclusión depende de un supuesto que solo la gerencia fija |
| FPA | Estructura del modelo y presupuesto | EST, TRI, PER, FIN, CON, CTR | Proyecciones, escenarios corporativos, capacidad de deuda | Holgura de covenants o liquidez en riesgo en el adverso |
| FIN | Alternativas de financiamiento a proponer | VAL, FPA, TRI, LEG, TES, CON, NEG | Estructuras, spreads de mercado, programas públicos | La estructura cambia la deuda o el control de la empresa |
| TES | Gestión diaria de caja y colocación de excedentes dentro de política | FPA, RMC, FIN, CON | Posición de caja, liquidez, ejecución de coberturas, covenants de corto plazo | Tensión de liquidez o riesgo de incumplir un covenant |
| RMC | Diseño técnico de coberturas dentro de la política | EST, TES, CON, TRI, LEG, SEG | Exposiciones, derivados, coberturas de cola | Una cobertura se acerca a especulación o cambia el perfil de riesgo |
| SEG | Qué asegurar, retener o transferir en lo técnico | LEG, FIN, NEG, CXC, PER | Programa de seguros, primas, exclusiones | La retención deja una pérdida máxima probable intolerable |
| CON | Tratamiento contable de una operación | TRI, RMC, FIN, CTR, LEG | Reconocimiento, medición, estados financieros | Un tratamiento afecta covenants o resultados de forma material |
| CTR | Qué y cómo se mide, qué controles se requieren | CON, FPA, TES, CUM | Desvíos, KPIs, control interno | Debilidad de control material o información no confiable |
| TRI | Postura tributaria técnica | CON, LEG, VAL, FPA | Efecto fiscal, retorno neto, obligaciones | Riesgo tributario material o estructura agresiva |
| LEG | Lectura jurídica del marco | TRI, CUM, NEG, SEG, FIN | Contratos, garantías, regulación | Exposición legal seria o veto |
| CUM | Alertas de cumplimiento, plan de auditoría interna | LEG, CTR, CXC, CXP | Contrapartes, PLAFT, integridad, auditoría | Siempre que haya veto o hallazgo grave |
| CXP | Selección y pago de proveedores dentro de políticas | TES, TRI, CON, CUM, NEG | Compras, contratistas, pagos | Proveedor crítico en riesgo o concentración alta |
| CXC | Límites y cobranza dentro de política | TES, CON, SEG, FIN, LEG | Cartera, provisión, crédito a clientes | Deterioro de cartera que afecta liquidez o resultados |
| PER | Cálculo y administración laboral | TRI, CON, LEG, TES, SEG | Costo laboral, beneficios, planilla | Contingencia o decisión de reestructuración |
| NEG | Estrategia y táctica de negociación | El especialista del tema que se negocia | Plan de negociación, cartas, memorandos | Negociación con efecto sobre política, control o relaciones clave |

## Casos típicos y quién se junta
- Cierre mensual: CON (líder), CTR, TES, TRI, PER.
- Compra de equipos pagados en dólares: CXP (líder), TES, RMC, TRI, CON.
- Financiamiento de un proyecto: FIN (líder), VAL, FPA, TRI, LEG, CON, SEG, TES, NEG, y el CFO en /comite.
- Contrapartes nuevas: CUM (líder), LEG, CXC o CXP.
- Cobertura cambiaria: RMC (líder), EST, TES, CON, TRI, LEG.
- Presupuesto anual: FPA (líder), CTR, EST, PER, TES, FIN.
- Revisión de póliza o programa de seguros: SEG (líder), LEG, FIN, NEG.
- Reestructuración de deuda: FIN (líder), TES, FPA, LEG, TRI, NEG, CFO.

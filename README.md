# CFO Multiagente (versión Proyecto de Claude)

Un CFO dirige, siete analistas ejecutan, un subgerente de control revisa en loop hasta que esté correcto, y el CFO conecta los puntos y entrega. La memoria de largo plazo es un archivo .md corto, sin Supabase.

## Estructura
```
cfo-multiagente/
├── 00_INSTRUCCIONES_PROYECTO.md   ← se PEGA en "Instrucciones del proyecto"
├── 01_CFO.md                      ← conocimiento del proyecto
├── 02_SUBGERENTE_CONTROL.md
├── PLANTILLAS.md
├── MEMORIA.md                     ← memoria viva (la reemplazas tras cada /cierre)
├── ARCHIVO_MEMORIA.md             ← histórico, no se lee al arrancar
└── analistas/
    ├── A1_macro_mercado_peruano.md
    ├── A1b_catalogo_series_BCRP.md   ← códigos de series y rutas de acceso a datos
    ├── A2_valoracion_finanzas_corporativas.md
    ├── A3_financiamiento_estructuracion.md
    ├── A4_riesgo_cambiario_tasas_coberturas.md
    ├── A5_seguros_reaseguros_art.md
    ├── A6_legal_regulatorio_tributario.md
    └── A7_negociacion_redaccion.md
```
Premisas tomadas de tus repos: orquestador único, un archivo por agente, pizarra con etiquetas que solo crece (boardroom-ai), secuencia sobre paralelismo, trazas de costos que el CFO lleva al P&L, checkpoint humano antes del refinamiento, correcciones que solo se vuelven reglas si son útiles (Multiagente_literario), y criterios aprendidos como reglas permanentes (legal-ai).

## Puesta en marcha (una vez)
1. Crea un Proyecto en Claude. Activa búsqueda web (los datos BCRP/INEI vigentes la necesitan). Si tienes el conector SPIJ, actívalo para A6.
2. Pega 00_INSTRUCCIONES_PROYECTO.md en las instrucciones del proyecto.
3. Sube todos los demás archivos al conocimiento del proyecto.
4. Abre MEMORIA.md y completa el perfil (sección 1). Vuelve a subirlo.

## Uso en cada consulta
1. Abre un chat nuevo dentro del proyecto (así cada consulta arranca limpia y solo carga MEMORIA.md).
2. Escribe la consulta. Opcional: /rapido, /estandar o /completo.
3. Corrige lo que no te cuadre; las correcciones generales quedarán como reglas.
4. Al terminar, escribe /cierre. Recibirás MEMORIA.md actualizado; reemplaza el archivo del proyecto (borra el viejo y sube el nuevo).

## Cómo no se satura
- Cada consulta es un chat nuevo; no arrastra conversaciones pasadas.
- Solo se lee MEMORIA.md (con topes). El histórico va en ARCHIVO_MEMORIA.md y no se lee salvo que haga falta.
- Solo se convocan los analistas necesarios y las hojas tienen tope de palabras.
- Si los archivos del proyecto crecen mucho, Claude usa recuperación en vez de cargar todo; mantener MEMORIA.md chica evita que el contexto fijo crezca.

## Datos del BCRP y del INEI
- El BCRP tiene API oficial (BCRPData). En el catálogo A1b están los códigos de las series más usadas, ya verificados contra los listados del BCRP.
- Si el entorno del proyecto no puede llamar la API directa, A1 lee las páginas de resultados de cada serie o te pide el CSV/XLS descargado de BCRPData.
- El INEI no tiene API oficial de series que hayamos encontrado; IPC y PBI se toman de BCRPData (fuente INEI) y el detalle de los informes técnicos.
- Revisa el catálogo cada cierto tiempo: el BCRP descontinúa y reemplaza series (por ejemplo, las de IPC base 2009).

## Límites a tener presentes
- Claude no puede escribir en los archivos del proyecto: el paso de reemplazar MEMORIA.md es manual.
- Los "agentes" son roles interpretados por turnos dentro de un mismo chat, no procesos separados. El loop de revisión es real (el rol revisor objeta y el analista corrige), pero comparten el mismo modelo; por eso las pruebas de aritmética exigen cálculo con herramienta cuando existe, y los datos vigentes exigen fuente y fecha.
- Si más adelante quieres agentes realmente aislados y archivos escritos automáticamente, el mismo diseño se porta a Claude Code como en tus otros repos (un SKILL.md por agente y MEMORIA.md en el repo).

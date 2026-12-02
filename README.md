# CFO Multiagente

Equipo financiero multiagente para un **Proyecto de Claude**: un CFO que dirige, siete analistas que ejecutan, un subgerente de control que revisa en loop hasta que el trabajo esté correcto, y una memoria de largo plazo en un archivo `.md` corto. Sin base de datos, sin Supabase.

Pensado para consultas de finanzas corporativas, financiamiento, coberturas, seguros, riesgo y negociación en el contexto peruano (BCRP, INEI, SBS, SMV), con rigor de fuentes y protocolo de auto-auditoría.

> Este repositorio no es código ejecutable: son instrucciones y archivos de conocimiento que se cargan en un Proyecto de Claude. Su análisis no sustituye asesoría legal, tributaria, de seguros ni de inversión regulada.

## Cómo funciona

```mermaid
flowchart TD
    U[Consulta del usuario] --> C0[CFO: encuadre y despacho]
    C0 --> A[Analistas A1..A7 en secuencia<br/>cada uno añade su hoja a la pizarra]
    A --> S{Subgerente de control<br/>6 pruebas por hoja}
    S -- OBSERVADO --> A
    S -- APROBADO o 3 vueltas --> C1[CFO: conecta los puntos<br/>cruces, contradicciones, segundo orden]
    C1 -- vacío detectado: un re-despacho --> A
    C1 --> I[Informe final + Control de calidad]
    I --> M[/cierre: MEMORIA.md actualizado/]
```

- **CFO** (`01_CFO.md`): encuadra, convoca solo a los analistas necesarios y, con la pizarra aprobada, conecta los puntos entre hojas para decidir.
- **Analistas** (`analistas/`): A1 Macro y mercado peruano, A2 Valoración y finanzas corporativas, A3 Financiamiento y estructuración, A4 Riesgo de mercado y coberturas, A5 Seguros y transferencia alternativa de riesgos, A6 Legal, regulatorio y tributario, A7 Negociación y redacción.
- **Subgerente de control** (`02_SUBGERENTE_CONTROL.md`): revisa cada hoja con 6 pruebas (fidelidad al encargo, hechos, aritmética, coherencia, abogado del diablo, cumplimiento) y devuelve observaciones numeradas hasta aprobar o agotar 3 vueltas.
- **Memoria** (`MEMORIA.md`): perfil, reglas aprendidas, decisiones vigentes e índice de consultas, con topes para no saturar tokens. El histórico va en `ARCHIVO_MEMORIA.md` y no se lee al arrancar.

Premisas heredadas de [boardroom-ai](https://github.com/JuanGayoso/boardroom-ai), [legal-ai](https://github.com/JuanGayoso/legal-ai) y [Multiagente_literario](https://github.com/JuanGayoso/Multiagente_literario): orquestador único, un archivo por agente, pizarra con etiquetas que solo crece, secuencia sobre paralelismo, trazas de costos, checkpoint humano y correcciones que solo se vuelven reglas si son útiles.

## Estructura del repositorio

```
CFO_Multiagente/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── 00_INSTRUCCIONES_PROYECTO.md   ← se PEGA en "Instrucciones del proyecto"
├── 01_CFO.md                      ← conocimiento del proyecto
├── 02_SUBGERENTE_CONTROL.md
├── PLANTILLAS.md
├── MEMORIA.md                     ← memoria viva (la reemplazas tras cada /cierre)
├── ARCHIVO_MEMORIA.md             ← histórico, no se lee al arrancar
├── analistas/
│   ├── A1_macro_mercado_peruano.md
│   ├── A1b_catalogo_series_BCRP.md
│   ├── A2_valoracion_finanzas_corporativas.md
│   ├── A3_financiamiento_estructuracion.md
│   ├── A4_riesgo_cambiario_tasas_coberturas.md
│   ├── A5_seguros_reaseguros_art.md
│   ├── A6_legal_regulatorio_tributario.md
│   └── A7_negociacion_redaccion.md
└── docs/
    ├── MANUAL_USUARIO.md
    ├── MANUAL_AGENTES.md
    ├── MANUAL_MEMORIA.md
    ├── MANUAL_DATOS_BCRP_INEI.md
    └── PERSONALIZACION.md
```

## Puesta en marcha (una vez)

1. Crea un Proyecto en Claude. Activa la búsqueda web (los datos vigentes del BCRP/INEI la necesitan). Si tienes el conector SPIJ, actívalo para A6.
2. Pega `00_INSTRUCCIONES_PROYECTO.md` en las instrucciones del proyecto.
3. Sube al conocimiento del proyecto todos los demás archivos `.md` de la raíz y de `analistas/`. Los de `docs/` son para ti y no hace falta subirlos.
4. Completa el perfil en `MEMORIA.md` (sección 1) y vuelve a subirlo.

## Uso en cada consulta

1. Abre un chat nuevo dentro del proyecto.
2. Escribe la consulta. Opcional: `/rapido`, `/estandar` o `/completo`.
3. Corrige lo que no te cuadre; las correcciones generales quedan como reglas.
4. Al terminar, `/cierre`. Reemplaza `MEMORIA.md` en el proyecto con el archivo actualizado que recibas.

Detalle completo en [docs/MANUAL_USUARIO.md](docs/MANUAL_USUARIO.md).

## Manuales

| Manual | Para qué |
|---|---|
| [MANUAL_USUARIO](docs/MANUAL_USUARIO.md) | Instalar, lanzar consultas, comandos, ejemplos y problemas frecuentes |
| [MANUAL_AGENTES](docs/MANUAL_AGENTES.md) | Qué hace cada rol, qué lee y qué entrega, cómo funciona el loop |
| [MANUAL_MEMORIA](docs/MANUAL_MEMORIA.md) | Cómo funciona la memoria, topes, /cierre y mantenimiento |
| [MANUAL_DATOS_BCRP_INEI](docs/MANUAL_DATOS_BCRP_INEI.md) | Acceso a datos del BCRP y del INEI y qué hacer si falla |
| [PERSONALIZACION](docs/PERSONALIZACION.md) | Añadir analistas, adaptar a otro país, portar a Claude Code |

## Límites a tener presentes

- Claude no puede escribir en los archivos del proyecto: reemplazar `MEMORIA.md` tras cada `/cierre` es un paso manual.
- Los "agentes" son roles interpretados por turnos en un mismo chat, no procesos aislados. El loop de revisión es real pero lo hace el mismo modelo; por eso la aritmética exige cálculo con herramienta cuando existe y los datos vigentes exigen fuente y fecha.
- El catálogo de series BCRP se verificó contra los listados del BCRP en diciembre de 2026; el BCRP puede descontinuar o reemplazar series.

## Licencia

[MIT](LICENSE) © 2026 Juan Gayoso.

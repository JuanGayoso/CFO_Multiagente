# CFO Multiagente

Una organización de administración y finanzas simulada para un **Proyecto de Claude**: un CFO, un Subgerente de Control independiente y 16 especialistas (contabilidad, controller, tesorería, FP&A, impuestos, financiamiento, riesgos y coberturas, seguros, legal, cumplimiento, compras, créditos y cobranzas, planillas, estudios económicos, valoración y negociación).

No es una cadena de mando. Es una **red de pares**: cada especialista decide cómo analizar lo suyo, consulta directamente a otros especialistas, discrepa con argumentos y sube al CFO solo lo que lo necesita. Cada uno tiene **memoria propia de mediano y largo plazo** donde acumula lecciones, cierra brechas de conocimiento y consolida su criterio. Sin base de datos, sin Supabase: todo vive en archivos `.md`.

Orientado al contexto peruano (BCRP, INEI, SBS, SMV, SUNAT), con rigor de fuentes y protocolo de auto-auditoría.

> Este repositorio no es código ejecutable: son instrucciones y archivos de conocimiento que se cargan en un Proyecto de Claude. Su análisis no sustituye asesoría legal, tributaria, contable, de seguros ni de inversión regulada.

## Cómo funciona

```mermaid
flowchart TD
    U[Consulta del usuario] --> S[Secretaría de la mesa<br/>abre el caso, propone ruta y líder]
    S --> L[Líder de caso<br/>el especialista más cercano al problema]
    L <--> P[Pares convocados<br/>interconsulta directa, disenso, objeción]
    L --> R{REV: Subgerente de Control<br/>6 pruebas, loop de hasta 3 vueltas}
    R -- OBSERVADO --> L
    R -- APROBADO --> D{¿Criterio de escalamiento?}
    D -- No --> E[Cierre en el área o la mesa]
    D -- Sí --> C[CFO integra y decide<br/>decisión contra criterio técnico queda registrada]
    C --> E
    E --> A[Notas de aprendizaje de cada participante]
    A --> M[/cierre: actualiza memoria de cada especialista y de la organización/]
```

Tres rutas: `/area` (cierra en la disciplina, sin CFO), `/mesa` (varias áreas, sube al CFO solo si cumple un criterio) y `/comite` (decisión grande, el CFO integra y decide).

Reglas que lo hacen una organización y no un pipeline:
- **Líder de caso**: lidera quien está más cerca del problema, no el CFO por defecto.
- **Autonomía profesional**: cada especialista decide método y profundidad, redefine la pregunta si no era la correcta y señala riesgos de su disciplina aunque nadie los pregunte.
- **Interconsulta entre pares**: pedidos directos con formato fijo y tope de idas y vueltas.
- **Disenso y objeción**: si dos áreas discrepan, ambas posturas quedan registradas; el CFO puede decidir contra un criterio técnico, pero queda anotado.
- **Veto de cumplimiento**: lo ilegal no lo supera nadie en la mesa.
- **Independencia**: nada sale de un área sin pasar por REV, y nadie revisa su propio trabajo.

## Memoria y aprendizaje

| Plazo | Dónde | Qué guarda |
|---|---|---|
| Corto | Pizarra del caso (en el chat) | Todo lo del caso en curso; desaparece al terminar |
| Mediano | `memoria/ID.md`, por especialista | Lecciones y brechas de conocimiento; caducan si no se reconfirman |
| Largo | `memoria/ID.md`, por especialista | Criterio experto consolidado y validado |
| Organización | `MEMORIA.md` | Perfil, reglas del usuario, decisiones vigentes, índice de casos |

Una lección se vuelve criterio de largo plazo si se confirma en dos casos distintos o si la valida el usuario, el revisor, una fuente oficial o un profesional. Las brechas se cierran con evidencia. Comandos `/brechas` y `/estudio` permiten estudiar fuera de un caso. Detalle en [docs/MANUAL_MEMORIA.md](docs/MANUAL_MEMORIA.md).

## Estructura del repositorio

```
CFO_Multiagente/
├── README.md · LICENSE · CHANGELOG.md
├── 00_INSTRUCCIONES_PROYECTO.md   ← se PEGA en "Instrucciones del proyecto"
├── CONSTITUCION.md                ← reglas de la mesa
├── DIRECTORIO.md                  ← fichas de colaboración de cada puesto
├── 01_CFO.md · 02_SUBGERENTE_CONTROL.md
├── PLANTILLAS.md
├── MEMORIA.md · ARCHIVO_MEMORIA.md
├── agentes/                       ← perfil de cada especialista
│   ├── EST  Estudios Económicos      (+ EST_catalogo_series_BCRP.md)
│   ├── VAL  Evaluación y Valoración  ├── FPA  Planeamiento Financiero
│   ├── FIN  Financiamiento           ├── TES  Tesorería
│   ├── RMC  Riesgos y Coberturas     ├── SEG  Seguros
│   ├── CON  Contabilidad             ├── CTR  Controller
│   ├── TRI  Impuestos                ├── LEG  Legal y Regulatorio
│   ├── CUM  Cumplimiento y Auditoría ├── CXP  Compras y Cuentas por Pagar
│   ├── CXC  Créditos y Cobranzas     ├── PER  Planillas y Personal
│   └── NEG  Negociación y Comunicaciones
├── memoria/                       ← memoria propia de cada especialista (16 archivos)
└── docs/                          ← manuales
```

## Puesta en marcha (una vez)

1. Crea un Proyecto en Claude. Activa la búsqueda web (los datos vigentes del BCRP/INEI la necesitan). Si tienes el conector SPIJ, actívalo (lo usan LEG, TRI, CUM y PER).
2. Pega `00_INSTRUCCIONES_PROYECTO.md` en las instrucciones del proyecto.
3. Sube al conocimiento del proyecto todos los demás `.md` de la raíz, de `agentes/` y de `memoria/`. Los de `docs/` son para ti.
4. Completa el perfil en `MEMORIA.md` (sección 1), incluidos marco contable, umbrales de escalamiento y niveles de autoridad. Vuelve a subirlo.

## Uso

1. Abre un chat nuevo en el proyecto, uno por caso.
2. Escribe la consulta. Opcional: `/area`, `/mesa` o `/comite`.
3. Corrige lo que no te cuadre; las correcciones generales se vuelven reglas.
4. Al terminar, `/cierre`: recibirás `ACTUALIZACION_MEMORIA.md` con los archivos que cambiaron; reemplázalos en el proyecto.
5. Cuando quieras que un especialista mejore sin un caso real: `/brechas` y `/estudio ID tema`.

## Manuales

| Manual | Para qué |
|---|---|
| [MANUAL_USUARIO](docs/MANUAL_USUARIO.md) | Instalar, lanzar casos, comandos, ejemplos y problemas frecuentes |
| [MANUAL_AGENTES](docs/MANUAL_AGENTES.md) | Qué hace cada puesto, cómo colaboran, escalan, discrepan y se revisan |
| [MANUAL_MEMORIA](docs/MANUAL_MEMORIA.md) | Memoria por plazos, aprendizaje, brechas, topes y /cierre |
| [MANUAL_DATOS_BCRP_INEI](docs/MANUAL_DATOS_BCRP_INEI.md) | Acceso a datos del BCRP y del INEI y qué hacer si falla |
| [PERSONALIZACION](docs/PERSONALIZACION.md) | Añadir puestos, adaptar a otro país, portar a Claude Code |

Reglas de fondo: [CONSTITUCION.md](CONSTITUCION.md) y [DIRECTORIO.md](DIRECTORIO.md).

## Límites a tener presentes

- Claude no puede escribir en los archivos del proyecto: reemplazar los archivos de memoria tras cada `/cierre` es un paso manual.
- Los especialistas son roles interpretados por turnos en un mismo chat, no procesos aislados. La interconsulta y el disenso son reales como método, pero los hace el mismo modelo; por eso la aritmética exige cálculo con herramienta cuando existe y los datos vigentes exigen fuente y fecha.
- Más puestos significan más archivos; el diseño limita el costo leyendo solo la memoria de quien participa.
- El catálogo de series BCRP se verificó contra los listados del BCRP en diciembre de 2026; el BCRP puede descontinuar o reemplazar series.

## Licencia

[MIT](LICENSE) © 2026 Juan Gayoso.

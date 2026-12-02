# Manual de usuario

## 1. Instalación en un Proyecto de Claude
1. Crea un Proyecto nuevo (por ejemplo "CFO Multiagente").
2. Activa la búsqueda web. Sin ella, EST no puede traer datos vigentes y te los pedirá.
3. Si tienes el conector SPIJ, actívalo: LEG, TRI, CUM y PER lo usan para leer normas antes de citarlas.
4. Copia todo `00_INSTRUCCIONES_PROYECTO.md` en "Instrucciones del proyecto".
5. Sube al conocimiento del proyecto: `CONSTITUCION.md`, `DIRECTORIO.md`, `01_CFO.md`, `02_SUBGERENTE_CONTROL.md`, `PLANTILLAS.md`, `MEMORIA.md`, `ARCHIVO_MEMORIA.md`, todo `agentes/` y todo `memoria/`.
6. Edita `MEMORIA.md` y completa la sección 1: perfil, marco contable y moneda funcional, umbrales de escalamiento al CFO, niveles de autoridad y alias. Vuelve a subirlo reemplazando el anterior.

## 2. Lanzar un caso
Abre un chat nuevo en el proyecto: un caso, un chat. La Secretaría lee `MEMORIA.md`, te dirá qué ruta propone y quién lidera, y trabajará leyendo solo la memoria de quienes participan.

Escribe el problema con lo que sepas: sector, etapa, monto, moneda, horizonte y objetivo. Si falta algo crítico, quien lidera preguntará lo mínimo.

Ejemplos:
- `/area ¿Cómo contabilizo la comisión de estructuración de un crédito puente?` (lidera CON, consulta TRI si hace falta).
- `/mesa Voy a pagar equipos por US$ 1,2 M en 6 meses con ingresos en soles. ¿Cubro?` (lidera CXP o RMC, con TES, TRI y CON).
- `/comite Estructura el financiamiento de un multifamily en Lince: 120 departamentos, obra de 22 meses, equity de US$ 4 M.` (lidera FIN, el CFO integra y decide).
- Sin ruta: `Un proveedor nuevo me pide adelanto del 30 %. ¿Qué hago?` La Secretaría propondrá una ruta.

## 3. Rutas
| Ruta | Cuándo | Qué pasa | Pasa por el CFO |
|---|---|---|---|
| `/area` | Problema de una disciplina, a lo sumo una interconsulta | El líder responde; REV revisa en una pasada abreviada | No |
| `/mesa` | Problema que cruza áreas | El líder integra el trabajo de sus pares; REV revisa con loop completo | Solo si cumple un criterio de escalamiento |
| `/comite` | Decisión grande o estructuración | Varias áreas; el CFO integra y decide; REV revisa también la síntesis | Sí |

Criterios de escalamiento (resumen): materialidad según tus umbrales, disenso no resuelto, decisión de política, exposición legal o contable seria, integración de tres o más áreas, información que solo tú puedes dar, o fuera de la autoridad del área.

## 4. Comandos
| Comando | Efecto |
|---|---|
| `/area`, `/mesa`, `/comite` | Fuerzan la ruta |
| `/limpio` | Solo el informe y una línea de trazabilidad |
| `/detalle` | Pizarra completa con hojas, interconsultas, disensos y revisiones |
| `/estado` | Qué se ha hecho y qué falta en el caso |
| `/cierre` | Cierra el caso y entrega `ACTUALIZACION_MEMORIA.md` |
| `/depurar-memoria` | Propone qué fusionar, promover o archivar, sin cerrar el caso |
| `/brechas [ID]` | Lista brechas de conocimiento abiertas, de todos o de un especialista |
| `/estudio ID tema` | El especialista estudia un tema o brecha fuera de un caso y propone entradas de memoria |

## 5. Qué recibes
Según la ruta: informe corto o informe del CFO. Lee siempre el bloque "Control de calidad": qué se verificó con fuente, qué queda a verificar, nivel de confianza, vueltas de revisión y si el caso escaló o se cerró en el área. Si hubo disenso, objeción o veto, aparecen con las posturas de cada área.

## 6. Enseñar a la organización
- Corrige en el chat: las correcciones generales se anotan como reglas tuyas (organización) o como lecciones del especialista que se equivocó.
- Aprobar o rechazar una conclusión cuenta como validación: una lección que tú validas puede pasar a criterio de largo plazo.
- `/brechas` te muestra qué no saben todavía; responder esas preguntas es la forma más rápida de que mejoren.
- `/estudio ID tema` (por ejemplo `/estudio TRI tratamiento de intereses capitalizados`): sesión de estudio sin caso, con fuentes y estado de verificación.

## 7. Cerrar y guardar
1. Escribe `/cierre`.
2. Recibirás un resumen, los cambios propuestos por archivo y un `ACTUALIZACION_MEMORIA.md` con el contenido completo solo de los archivos que cambiaron.
3. En el proyecto, reemplaza esos archivos (borra el anterior y sube el nuevo). Si hubo archivado, pega el bloque al final de `ARCHIVO_MEMORIA.md`.

Si no haces `/cierre`, no se guarda nada. Detalle en [MANUAL_MEMORIA](MANUAL_MEMORIA.md).

## 8. Problemas frecuentes
| Problema | Qué hacer |
|---|---|
| EST no consigue un dato del BCRP | Sube el CSV o XLS descargado de BCRPData. Ver [MANUAL_DATOS_BCRP_INEI](MANUAL_DATOS_BCRP_INEI.md) |
| Todo sube al CFO | Define tus umbrales en `MEMORIA.md`; si no están, el líder los propone y los confirmas |
| Nada llega al CFO y quiero su visión | Usa `/comite` o pide "que lo vea el CFO" |
| Se convocan más especialistas de los necesarios | Indica cuáles quieres, por ejemplo "solo CON y TRI" |
| El informe es demasiado largo | `/limpio` o `/area`; pide "máximo 1 página" |
| Dos áreas no se ponen de acuerdo | Es normal: queda como [DISENSO]; decide tú o el CFO con las posturas a la vista |
| La memoria creció demasiado | `/depurar-memoria`, luego `/cierre` |
| Una cifra o norma no parece correcta | Pide el estado de verificación ([V], [E], [I]); lo [I] es a verificar |

## 9. Buenas prácticas
- Un caso, un chat.
- Define umbrales de escalamiento y niveles de autoridad: es lo que hace que la organización funcione en red.
- Aporta datos reales (cartera, contratos, pólizas, estados de cuenta): las brechas sembradas en cada memoria los piden.
- No guardes nombres de clientes ni datos personales: usa alias.
- Valida con profesionales lo que el informe marque en "Validaciones profesionales requeridas".

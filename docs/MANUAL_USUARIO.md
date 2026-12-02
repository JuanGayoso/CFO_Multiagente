# Manual de usuario

## 1. Instalación en un Proyecto de Claude
1. En Claude, crea un Proyecto nuevo (por ejemplo "CFO Multiagente").
2. Activa la búsqueda web. Sin ella, A1 no puede traer datos vigentes y te los pedirá.
3. Si tienes el conector SPIJ, actívalo: A6 lo usa para leer normas antes de citarlas.
4. Abre `00_INSTRUCCIONES_PROYECTO.md`, copia todo y pégalo en "Instrucciones del proyecto".
5. Sube al conocimiento del proyecto: `01_CFO.md`, `02_SUBGERENTE_CONTROL.md`, `PLANTILLAS.md`, `MEMORIA.md`, `ARCHIVO_MEMORIA.md` y todo `analistas/`.
6. Edita `MEMORIA.md` y completa la sección 1 (perfil). Vuelve a subirlo reemplazando el anterior.

## 2. Lanzar una consulta
Abre un chat nuevo dentro del proyecto. Cada consulta en un chat nuevo mantiene el contexto limpio y solo carga `MEMORIA.md`.

Escribe la consulta con lo que sepas: sector, etapa, monto, moneda, horizonte y objetivo. Si falta algo crítico, el CFO preguntará entre 3 y 5 cosas como máximo.

Ejemplos:
- `/rapido ¿Conviene cubrir con NDF la compra de equipos por US$ 1,2 M que pago en 6 meses con ingresos en soles?`
- `/completo Estructura el financiamiento de un multifamily en Lince: terreno ya comprado, 120 departamentos, obra de 22 meses, equity de US$ 4 M.`
- `/estandar Prepara la solicitud de cotización de seguros CAR + ALOP para este proyecto` (adjunta planos y cronograma si los tienes).

## 3. Modos
| Modo | Cuándo | Qué hace |
|---|---|---|
| `/rapido` | Pregunta puntual | CFO + máximo 1 analista + revisión abreviada del subgerente (1 pasada) |
| `/estandar` | Por defecto | 2 a 4 analistas, loop de revisión hasta 3 vueltas |
| `/completo` | Estructuración o decisión grande | Todos los analistas necesarios, checkpoint contigo antes de refinar, revisión final de la síntesis del CFO |

Si no indicas modo, el CFO elige uno y te lo dice en la primera frase.

## 4. Comandos
| Comando | Efecto |
|---|---|
| `/rapido`, `/estandar`, `/completo` | Fuerzan el modo |
| `/limpio` | Muestra solo el informe final y una línea de trazabilidad |
| `/detalle` | Muestra la pizarra completa con todas las hojas y revisiones |
| `/estado` | Qué se ha hecho y qué falta en la consulta |
| `/cierre` | Cierra la consulta y entrega `MEMORIA.md` actualizado |
| `/depurar-memoria` | Propone qué consolidar o archivar, sin cerrar la consulta |

## 5. Qué recibes
Por defecto: la pizarra condensada (cada hoja en pocas líneas y las observaciones del subgerente resumidas) y luego el informe del CFO con conclusión primero, contexto macro, supuestos, análisis y cruces, alternativas, riesgos y coberturas, implementación, condiciones de quiebre, datos a verificar, validaciones profesionales y control de calidad.

Lee siempre el bloque "Control de calidad": dice qué se verificó con fuente, qué quedó a verificar, el nivel de confianza y qué limitaciones el subgerente no pudo cerrar.

## 6. Corregir y enseñar
Si algo no te cuadra, corrígelo en el chat. Las correcciones generales se convertirán en reglas al hacer `/cierre`; las específicas de un caso solo quedan en el índice. Ejemplo de regla: "En cartas a corredores, siempre pedir cotización con y sin fronting."

## 7. Cerrar y guardar memoria
1. Escribe `/cierre`.
2. Recibirás un resumen, los cambios propuestos a la memoria y el `MEMORIA.md` completo actualizado.
3. En el proyecto, borra el `MEMORIA.md` anterior y sube el nuevo. Si hubo archivado, pega el bloque indicado al final de `ARCHIVO_MEMORIA.md` y vuelve a subirlo.

Si no haces `/cierre`, no se guarda nada. Detalle en [MANUAL_MEMORIA](MANUAL_MEMORIA.md).

## 8. Problemas frecuentes
| Problema | Qué hacer |
|---|---|
| A1 no consigue un dato del BCRP | Sube el CSV o XLS descargado de BCRPData. Ver [MANUAL_DATOS_BCRP_INEI](MANUAL_DATOS_BCRP_INEI.md) |
| El informe es demasiado largo | Usa `/limpio` o `/rapido`; pide "máximo 1 página" |
| El equipo convoca más analistas de los necesarios | Indica cuáles quieres, por ejemplo "solo A2 y A4" |
| El subgerente da vueltas sin cerrar | Tras 3 vueltas lo eleva como limitación; decide tú si se acepta o se aporta el dato que falta |
| La memoria creció demasiado | `/depurar-memoria`, luego `/cierre` |
| Una cifra o norma no parece correcta | Pide el estado de verificación ([V], [E], [I]) de esa afirmación; lo marcado [I] es a verificar |
| Respuesta en otro idioma | Pídelo explícitamente; por defecto es español peruano profesional |

## 9. Buenas prácticas
- Una consulta, un chat.
- Da cifras reales cuando las tengas; el equipo marca como supuesto lo que invente.
- Adjunta contratos, term sheets, pólizas y cronogramas: A6 y A7 los revisan.
- Valida con profesionales lo que el informe marque en "Validaciones profesionales requeridas".

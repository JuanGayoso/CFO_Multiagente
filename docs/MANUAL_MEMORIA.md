# Manual de memoria y aprendizaje

## 1. Objetivo
Que cada especialista sea más experto con cada caso, sin gastar tokens leyendo el pasado. Memoria acotada, por plazos, sin base de datos y sin Supabase.

## 2. Los cuatro niveles
| Nivel | Dónde | Qué guarda | Vida |
|---|---|---|---|
| Corto | Pizarra del caso | El caso en curso | Termina con el caso |
| Mediano | `memoria/ID.md`, bloques Lecciones y Brechas | Lecciones, hipótesis y brechas de conocimiento | Caduca si no se reconfirma |
| Largo | `memoria/ID.md`, bloque Criterio experto | Criterios, reglas de decisión y checklists validados | Permanente, con "revisar cuando" |
| Organización | `MEMORIA.md` | Perfil, reglas del usuario, decisiones vigentes, índice de casos | Permanente, con topes |

`ARCHIVO_MEMORIA.md` guarda lo retirado y no se lee al arrancar.

## 3. Qué se lee y cuándo
Al abrir un caso: `MEMORIA.md` siempre y, de los especialistas que participan, solo su `memoria/ID.md`. Nunca la memoria de quien no participa y nunca `ARCHIVO_MEMORIA.md`, salvo que el índice lo señale o tú lo pidas.

## 4. Memoria de cada especialista
**Lecciones (mediano plazo).** Algo aprendido o una hipótesis que aún no está consolidada. Cada una con estado [V]/[E]/[I], casos donde se vio, fecha y origen (usuario, REV, profesional o propia).
**Brechas.** Qué le falta saber a ese especialista: una pregunta o vacío, qué lo cerraría (dato, norma, documento, respuesta tuya, profesional), desde cuándo y prioridad. Cada archivo viene sembrado con brechas iniciales (por ejemplo, TES: "¿con qué bancos opera y qué líneas tiene?").
**Criterio experto (largo plazo).** Principios y reglas de decisión que ya demostraron servir. Cada uno con estado [V] o [E], qué lo validó y cuándo revisarlo.

Topes por especialista: 12 lecciones, 8 brechas, 20 criterios.

## 5. Reglas de ciclo de vida
- **Entrada**: una lección entra cuando surge de un caso con evidencia o de una corrección. Una corrección tuya es siempre válida como origen.
- **Promoción a largo plazo**: una lección pasa a criterio si (a) se confirmó en dos casos distintos, o (b) la validó el usuario, REV, una fuente oficial o un profesional. Las entradas [I] no se promueven: primero se verifican.
- **Caducidad**: una lección que no se reconfirma en 6 casos o 120 días se archiva.
- **Cierre de brecha**: solo con evidencia (dato, norma, documento, tu respuesta, profesional). Al cerrarse, la brecha se convierte en lección o criterio con esa evidencia.
- **Reemplazo**: si un caso, tú o una fuente contradicen una entrada, se marca "reemplazada" y se anota por qué. Un criterio de largo plazo solo se reemplaza con tu confirmación o con fuente oficial, no por una sola hoja.
- **Aprendizaje cruzado**: si lo que aprende un especialista sirve a otro, lo indica en su nota ("para ID") y el otro lo recoge como lección propia.
- **Fusión y archivo**: al pasar un tope, `/cierre` fusiona entradas parecidas y archiva las menos útiles, y lo informa.

## 6. Qué no se guarda nunca
- Cifras de mercado vigentes como si fueran actuales (si algo se anota, lleva fecha y "caduca").
- Nombres de clientes, contrapartes o trabajadores y datos personales: se usan alias definidos en `MEMORIA.md`.
- Conclusiones de un caso sin generalizar con evidencia: aprender es generalizar, no archivar.
- Entradas inventadas o no verificadas marcadas como [V].

## 7. Nota de aprendizaje
Al final de cada caso, cada participante escribe 3 líneas como máximo (`PLANTILLAS.md`, sección 7): qué aprendió (lección, brecha cerrada o criterio), qué le faltó (brecha nueva o vigente) y qué haría distinto.

## 8. Memoria de la organización
Perfil (incluidos marco contable, moneda funcional, régimen tributario, umbrales de escalamiento, niveles de autoridad y alias), reglas aprendidas del usuario, decisiones vigentes con condición de revisión e índice de casos de una línea. Topes: 150 palabras de perfil, 25 reglas, 15 decisiones, 30 líneas de índice.

## 9. /cierre paso a paso
1. La Secretaría recoge las notas de aprendizaje y las correcciones que hiciste.
2. Propone cambios por archivo: AÑADIR, MODIFICAR, PROMOVER, ARCHIVAR, ELIMINAR.
3. REV revisa que no haya [I] promovidas, cifras vigentes, datos personales ni promociones sin evidencia.
4. Entrega `ACTUALIZACION_MEMORIA.md`: el contenido completo nuevo solo de los archivos que cambiaron, separado por `=== ARCHIVO: ruta ===`.
5. Tú reemplazas esos archivos en el proyecto (y, si hubo archivado, pegas el bloque al final de `ARCHIVO_MEMORIA.md`).

## 10. Estudiar sin un caso
- `/brechas [ID]`: lista brechas abiertas con prioridad y qué las cerraría.
- `/estudio ID tema`: el especialista busca fuentes, lee la norma si aplica, redacta hallazgos con [V]/[E]/[I] y propone entradas de memoria. Pasa por REV abreviado y se guarda con `/cierre`.
Es la forma de "cerrar brechas" sin esperar el caso adecuado.

## 11. Mantenimiento
- Cada cierto tiempo, `/depurar-memoria` para fusionar y archivar.
- Guarda copias fechadas de los archivos de `memoria/` antes de reemplazarlos.
- No subas a un repositorio público la memoria real si contiene datos confidenciales; este repo trae las plantillas con brechas sembradas.

## 12. Por qué no se satura
Un caso por chat; solo se lee la memoria de quien participa; topes por archivo; lo caducado se archiva; los datos vigentes no se memorizan; las hojas tienen tope de palabras.

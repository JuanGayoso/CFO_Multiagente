# Manual de memoria

## 1. Objetivo
Que el equipo recuerde lo que cambia decisiones futuras sin gastar tokens leyendo el pasado. Memoria acotada, sin base de datos y sin Supabase.

## 2. Archivos
| Archivo | Se lee al arrancar | Contenido |
|---|---|---|
| `MEMORIA.md` | Sí, siempre | Perfil, reglas aprendidas, decisiones vigentes, índice de consultas |
| `ARCHIVO_MEMORIA.md` | No, solo si el índice señala algo relevante o lo pides | Reglas retiradas, decisiones caducadas, fichas ampliadas |

## 3. Topes
- Perfil: 150 palabras.
- Reglas aprendidas: 25.
- Decisiones vigentes: 15.
- Índice de consultas: 30 líneas.

Al pasar un tope, `/cierre` mueve lo más antiguo o inactivo a `ARCHIVO_MEMORIA.md` y lo informa.

## 4. Qué se guarda y qué no
Se guarda: perfil estable, correcciones generales del usuario (reglas), decisiones adoptadas con fecha y condición de revisión, y una línea por consulta.
No se guarda: datos de mercado como si fueran vigentes (si se anota alguno, lleva fecha y "caduca"), informes completos ni conversaciones.

## 5. Formatos (resumen; ver `PLANTILLAS.md`)
- Regla: `R## | regla en una frase imperativa | origen: corrección del usuario AAAA-MM-DD | alcance`
- Decisión: `D## | decisión | fecha | revisar cuando: fecha o evento`
- Ficha de consulta: `AAAA-MM-DD | tema | modo | conclusión en ≤20 palabras | decisión del usuario | caduca`

## 6. Ciclo de vida
1. **Arranque de chat:** el CFO lee `MEMORIA.md` y aplica perfil y reglas sin recitarlos.
2. **Durante la consulta:** las correcciones se anotan mentalmente; nada se guarda todavía.
3. **`/cierre`:** el CFO entrega resumen, cambios propuestos (AÑADIR / MODIFICAR / ELIMINAR / ARCHIVAR), `MEMORIA.md` completo actualizado y, si corresponde, el bloque para `ARCHIVO_MEMORIA.md`.
4. **Tú:** reemplazas `MEMORIA.md` en el proyecto.

Una corrección se vuelve regla solo si es general y útil. Si es específica de un caso, va al índice.

## 7. Conflictos
Si lo que dices hoy contradice la memoria, manda lo de hoy y el CFO propone actualizarla. Una regla nueva que contradice una vieja la reemplaza y se anota cuál.

## 8. Mantenimiento
- Cada cierto tiempo, `/depurar-memoria` para consolidar reglas parecidas y archivar decisiones caducadas.
- Respaldo: guarda copias fechadas de `MEMORIA.md` en tu computador antes de reemplazarlo.
- Versionado: este repositorio es una buena plantilla; no subas aquí tu memoria real si contiene datos confidenciales de clientes o proyectos.

## 9. Por qué no se satura
Cada consulta es un chat nuevo, solo se lee un archivo corto con topes, el histórico no se carga por defecto y las hojas de analista tienen tope de palabras.

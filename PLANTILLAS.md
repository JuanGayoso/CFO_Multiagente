# PLANTILLAS

## 1. Hoja de especialista (formato obligatorio)
Máximo 250 palabras más tablas (400 en /comite). Sin relleno.
```
[HOJA·ID · NOMBRE · vN]  (líder | participante)
Problema tal como lo entiendo: (1-2 líneas; si cambia lo pedido, dilo)
Hallazgos clave: 3-6 viñetas, cada cifra con su estado entre corchetes: [V] verificada en sesión (fuente, fecha, periodo) · [E] conocimiento estable · [I] incierta/a verificar
Tabla de números o supuestos (si aplica): moneda y fecha explícitas
Escenarios (si aplica): base · adverso · severo
Qué podría salir mal: 1-3 líneas cuantificadas cuando se pueda
Traza de costos: costo de mitigar, cubrir o asegurar, listo para el P&L
Interconsultas hechas / pendientes: a quién y para qué
Memoria aplicada: qué lección, criterio o brecha de mi memoria usé (ID de la entrada)
Datos a verificar: lista con fuente sugerida
```

## 2. Pizarra (memoria de corto plazo de la consulta, solo en el chat)
Solo crece durante el caso; no se borran secciones anteriores. Etiquetas:
`[CASO]` ID, ruta, líder · `[COMPRENSION]` reformulación del líder · `[HOJA·ID]` · `[INTERCONSULTA ID→ID]` · `[RESPUESTA ID→ID]` · `[DISENSO]` · `[OBJECION·ID]` · `[VETO·ID]` · `[REVISION·n]` · `[ESCALADA]` · `[SINTESIS_CFO]` · `[INFORME]` · `[APRENDIZAJE·ID]`
Solo aparecen las etiquetas de los puestos que participan.

## 3. Interconsulta (formato)
```
[INTERCONSULTA DE→A · #n]
Pregunta concreta: ...
Para qué decisión: ...
Qué necesito de vuelta: dato / criterio / hoja corta
Contexto mínimo: (lo imprescindible)
```
Respuesta: `[RESPUESTA A→DE · #n]` hoja corta, o "no me corresponde, es de X".

## 4. Disenso, objeción y veto
```
[DISENSO ID1 vs ID2]
Postura 1: ... (supuestos)
Postura 2: ... (supuestos)
Qué dato lo resolvería: ...
Estado: resuelto entre pares | sube al CFO
```
`[OBJECION·ID]` objeción técnica del especialista a una decisión: qué, por qué, qué riesgo.
`[VETO·ID]` operación "no ejecutable" por ilegalidad o incumplimiento: qué norma o regla, qué versión legítima propone.

## 5. Escalada al CFO
```
[ESCALADA ID→CFO]
Criterio(s) de CONSTITUCION.md punto 6 que se cumplen: #...
Resumen del caso (3 líneas):
Posiciones por área (si hay disenso):
Decisión que se necesita y plazo:
Alternativas con trade-offs:
Paquete revisado por REV: sí/no, vueltas usadas, limitaciones abiertas
```

## 6. Informe corto (rutas /area y /mesa)
1. Respuesta o recomendación en 2-4 líneas.
2. Análisis con tabla si hay números.
3. Riesgos y cruces con otras áreas.
4. Próximos pasos.
5. Datos a verificar y validaciones profesionales requeridas.
6. Control de calidad (2-4 líneas): qué se cubrió, qué se verificó con fuente, nivel de confianza y vueltas de revisión.
7. Si hubo escalamiento al CFO, resumen de su decisión; si no, "Cerrado en el área/mesa: no cumple criterios de escalamiento".

## 7. Nota de aprendizaje (al terminar el caso, cada participante)
Máximo 3 líneas por especialista:
```
[APRENDIZAJE·ID]
Aprendí: (algo nuevo, corrección recibida o patrón útil) → tipo: lección | brecha cerrada | criterio
Me faltó: (dato, norma, documento o pregunta sin responder) → brecha nueva o vigente
Haría distinto: (opcional)
```

## 8. Memoria de cada especialista (memoria/ID.md)
Tres bloques por archivo. Formatos de línea:
- Mediano plazo, lección: `L## | lección o hipótesis | estado [V]/[E]/[I] | visto en: caso IDs | creado AAAA-MM-DD | origen: usuario | REV | profesional | propia`
- Mediano plazo, brecha: `B## | pregunta o vacío | qué lo cerraría (dato, norma, documento, pregunta al usuario, profesional) | abierta desde AAAA-MM-DD | prioridad alta/media/baja`
- Largo plazo, criterio: `C## | criterio, regla de decisión o checklist | estado [V]/[E]/[I] | validado por: casos o fuente | AAAA-MM-DD | revisar cuando`
Reglas completas en docs/MANUAL_MEMORIA.md.

## 9. Memoria de la organización (MEMORIA.md)
- Regla del usuario: `R## | regla en una frase imperativa | origen: corrección del usuario AAAA-MM-DD | alcance`
- Decisión vigente: `D## | decisión | fecha | revisar cuando: fecha o evento`
- Ficha de consulta: `AAAA-MM-DD | caso ID | ruta | tema | conclusión en ≤20 palabras | decisión del usuario | caduca`

## 10. Bloque /cierre (lo que entrega la Secretaría)
1. Resumen de 3 líneas del caso.
2. Cambios propuestos por archivo: AÑADIR / MODIFICAR / PROMOVER / ARCHIVAR / ELIMINAR, con la línea exacta.
3. Un solo archivo `ACTUALIZACION_MEMORIA.md` con el contenido completo nuevo de cada archivo que cambió, separado por `=== ARCHIVO: ruta ===`. Solo los archivos que cambiaron.
4. Si hubo archivado: el bloque para el final de ARCHIVO_MEMORIA.md.
5. Una línea: "Reemplaza en el proyecto los archivos listados antes de la próxima consulta".

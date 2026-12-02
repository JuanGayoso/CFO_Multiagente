# Personalización

## 1. Añadir un puesto
1. Crea `agentes/ID_nombre.md` con: rol, cuándo participa, dominio, reglas de trabajo y fuentes. Copia la estructura de cualquier puesto existente; deja la línea de colaboración y memoria al inicio.
2. Crea `memoria/ID.md` con bloques de lecciones, brechas (siembra 2-3 brechas iniciales) y criterio experto.
3. Añade su ficha en `DIRECTORIO.md` (qué decide solo, a quién consulta, quién lo consulta, cuándo escala) y su ID en `CONSTITUCION.md` (punto 1).
4. Menciónalo en `00_INSTRUCCIONES_PROYECTO.md`, en `docs/MANUAL_AGENTES.md` y en el README.
5. Sube ambos archivos al proyecto.

Puestos que podrías añadir: Relación con Inversionistas, Gestión de Proyectos (PMO), Seguridad de la Información, Sostenibilidad y Finanzas Verdes, Fusiones y Adquisiciones.

## 2. Quitar un puesto
Elimina su archivo en `agentes/` y `memoria/`, su ficha en `DIRECTORIO.md` y su mención en `CONSTITUCION.md`. Si otro puesto lo consultaba, reasigna esas interconsultas.

## 3. Ajustar la estructura de poder
- Criterios de escalamiento: `CONSTITUCION.md`, punto 6; los umbrales concretos van en `MEMORIA.md`.
- Autoridad de cada área: ficha en `DIRECTORIO.md` y niveles de autoridad en `MEMORIA.md`.
- Para una organización más jerárquica: reduce el punto 6 de la constitución a "escala todo al CFO" y fija al CFO como líder de todos los casos.
- Para una organización más plana: sube los umbrales de materialidad y amplía lo que decide cada área sin escalar.
- Vetos: `CONSTITUCION.md`, punto 7.

## 4. Adaptar a otro país
- Reemplaza el marco local en `EST` y su catálogo de series, `FIN` (instrumentos y programas), `SEG`, `LEG`, `TRI`, `CUM`, `PER`, `CON` y `CTR` (normas de control y contabilidad locales).
- Verifica cada código de serie y cada norma contra fuentes oficiales; no copies de otro país.
- Revisa `01_CFO.md` y las fuentes de datos.

## 5. Cambiar topes y rigor
- Palabras por hoja: `PLANTILLAS.md`, sección 1.
- Vueltas del loop: `02_SUBGERENTE_CONTROL.md`.
- Topes de memoria y caducidad: `docs/MANUAL_MEMORIA.md`, `00_INSTRUCCIONES_PROYECTO.md` y cada `memoria/ID.md`.
- Máximo de interconsultas por caso: `CONSTITUCION.md`, punto 5.

## 6. Portar a Claude Code
- `CLAUDE.md` en la raíz con el contenido de `00_INSTRUCCIONES_PROYECTO.md` y `CONSTITUCION.md`.
- Un `SKILL.md` por puesto, a partir de `agentes/ID_*.md`, con su `memoria/ID.md` dentro del repositorio.
- Con shell, los agentes escriben su propia memoria al hacer `/cierre`, los cálculos (TIR, Monte Carlo) corren con scripts y la API del BCRP se consulta directamente.
- Con subagentes reales, cada especialista corre aislado y las interconsultas son mensajes entre agentes.
Ventajas: memoria que se escribe sola y aislamiento real. Costo: más consumo de tokens por caso.

## 7. Contribuir
Issues y pull requests son bienvenidos. Al proponer cambios en códigos de series o en normas, incluye la fuente donde se verificaron. No incluyas datos confidenciales de clientes en ejemplos ni en memorias.

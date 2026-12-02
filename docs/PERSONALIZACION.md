# Personalización

## 1. Añadir un analista
1. Crea `analistas/A8_nombre.md` con: rol, cuándo se convoca, dominio, reglas de trabajo y fuentes. Copia la estructura de cualquier analista existente.
2. Debe entregar la hoja de `PLANTILLAS.md` (sección 1) con estados [V]/[E]/[I] y traza de costos.
3. Añade su etiqueta a la pizarra en `PLANTILLAS.md` (sección 2).
4. Menciónalo en `00_INSTRUCCIONES_PROYECTO.md` (lista de archivos) y en `docs/MANUAL_AGENTES.md`.
5. Sube el archivo al proyecto.

## 2. Adaptar a otro país
- Reemplaza el marco local en A1 (BCRP/INEI), A3 (instrumentos y programas públicos), A5 (supervisor y mercado de seguros) y A6 (leyes y tributación).
- Reemplaza `analistas/A1b_catalogo_series_BCRP.md` por un catálogo del banco central y del instituto de estadística del país, verificado contra sus listados.
- Revisa `01_CFO.md` (menciones a Perú) y las fuentes de datos.

## 3. Cambiar el rigor o el tamaño
- Topes de palabras: `00_INSTRUCCIONES_PROYECTO.md`, sección "Economía de tokens", y `PLANTILLAS.md`.
- Número máximo de vueltas del loop: `02_SUBGERENTE_CONTROL.md`, sección "Reglas del loop".
- Topes de memoria: `MEMORIA.md` (bloque de mantenimiento) y `00_INSTRUCCIONES_PROYECTO.md`.

## 4. Portar a Claude Code
El diseño se traslada al estilo de tus otros repositorios:
- `CLAUDE.md` en la raíz con el contenido de `00_INSTRUCCIONES_PROYECTO.md`.
- Un `SKILL.md` por agente en `agents/<rol>/`, a partir de `01_CFO.md`, `02_SUBGERENTE_CONTROL.md` y cada analista.
- `MEMORIA.md` dentro del repo, escrito automáticamente por el agente al hacer `/cierre`.
- Con shell disponible, los cálculos (TIR, Monte Carlo) y las descargas de la API del BCRP se ejecutan con scripts.
Ventajas: agentes realmente aislados y memoria que se escribe sola. Costo: más consumo de tokens por consulta y menos control del contexto.

## 5. Contribuir
Issues y pull requests son bienvenidos. Al proponer cambios en códigos de series o en normas, incluye la fuente donde se verificaron. No incluyas datos confidenciales de clientes en ejemplos ni en memorias.

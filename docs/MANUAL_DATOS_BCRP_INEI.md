# Manual de datos: BCRP e INEI

## 1. BCRP
El BCRP ofrece una API oficial en BCRPData. Sintaxis (GET):

`https://estadisticas.bcrp.gob.pe/estadisticas/series/api/[códigos]/[formato]/[periodo inicial]/[periodo final]/[idioma]`

- Entre 1 y 10 códigos separados por guion, de la misma frecuencia (si se mezclan, se toma la frecuencia de la primera).
- Formatos: html (por defecto), xls, xml, json, jsonp, txt, csv. Idioma: esp o ing.
- Sin periodos, devuelve lo más reciente. Define siempre el rango.
- También acepta POST con las variables `series`, `formato`, `fechaini`, `fechafin` e `idioma`.
- No requiere registro.

Los códigos verificados de las series más usadas están en `agentes/EST_catalogo_series_BCRP.md`.

## 2. Orden de acceso que sigue EST
1. Páginas de resultados de cada serie en BCRPData (se leen por búsqueda o fetch web).
2. API directa.
3. Archivo CSV o XLS que tú subes.
4. Si solo hay fragmentos parciales, EST declara "dato parcial" y no completa la serie.

Siempre se registra: código, nombre exacto, periodo de referencia, fecha de última actualización y si el dato es preliminar.

## 3. Cómo descargar tú una serie (vía de respaldo)
1. Entra a BCRPData (estadisticas.bcrp.gob.pe/estadisticas/series), "Consultar listas sin suscripción".
2. Busca la serie por categoría o por código (por ejemplo `PD04638PD`).
3. Define el rango y descarga en XLS o CSV, o usa la URL de la API con `/csv/`.
4. Sube el archivo al chat.

## 4. INEI
No se encontró una API oficial de series económicas. Rutas prácticas:
- IPC y PBI: desde BCRPData, donde figuran como series con fuente INEI.
- Detalle y metodología: informes técnicos mensuales del INEI.
- Encuestas y censos: descarga de bases de datos y microdatos del portal del INEI (descarga de archivos, no consulta de series).

## 5. Lo que no cubre el catálogo
Curva soberana, CDS, índice de precios de departamentos, precio/alquiler, morosidad y cartera de alto riesgo, colocaciones MIVIVIENDA, Encuesta de Expectativas y alertas ENFEN. EST los busca en MEF, SBS, BCRP, CAPECO/ASEI/Tinsa, Fondo MIVIVIENDA y ENFEN, y cita la fuente.

## 6. Mantenimiento del catálogo
El BCRP descontinúa y reemplaza series (por ejemplo, IPC base 2009). Revisa el catálogo cada cierto tiempo y reemplaza códigos que figuren como descontinuados. Hay casos con dos códigos para el mismo concepto (EMBIG Perú diario); confirma el vigente en los metadatos.

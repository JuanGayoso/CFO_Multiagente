# Changelog

## 2.0.0 (2026-12-02)
- De jerarquía a red de pares: constitución de la mesa (`CONSTITUCION.md`) con Secretaría, líder de caso, autonomía profesional, interconsulta directa, disenso, objeción técnica, veto de cumplimiento y criterios de escalamiento al CFO.
- Tres rutas: `/area`, `/mesa`, `/comite` (reemplazan `/rapido`, `/estandar`, `/completo`). Muchos casos se cierran sin pasar por el CFO.
- 9 puestos nuevos de administración y finanzas: Contador (CON), Controller (CTR), Tesorero (TES), Planeamiento Financiero (FPA), Impuestos (TRI), Compras y Cuentas por Pagar (CXP), Créditos y Cobranzas (CXC), Planillas y Personal (PER), Cumplimiento y Auditoría Interna (CUM). Legal ya no incluye impuestos ni cumplimiento.
- Los 7 analistas se renombran como especialistas con ID (EST, VAL, FIN, RMC, SEG, LEG, NEG); `analistas/` pasa a `agentes/`.
- Memoria propia por especialista en `memoria/ID.md`: lecciones y brechas (mediano plazo) y criterio experto (largo plazo), con promoción, caducidad y brechas sembradas. Comandos `/brechas` y `/estudio`.
- `/cierre` entrega `ACTUALIZACION_MEMORIA.md` solo con los archivos que cambiaron.
- `DIRECTORIO.md` con fichas de colaboración y casos típicos. Manuales actualizados.

## 1.0.0 (2026-12-01)
- CFO, subgerente de control y siete analistas (A1 a A7), a partir del system prompt original del agente financiero senior.
- Pizarra con etiquetas, loop de revisión de hasta 3 vueltas y modos `/rapido`, `/estandar`, `/completo`.
- Memoria de largo plazo en `MEMORIA.md` con topes, `ARCHIVO_MEMORIA.md` y comandos `/cierre` y `/depurar-memoria`.
- Catálogo de series BCRPData verificadas (`analistas/A1b_catalogo_series_BCRP.md`) y recetario de acceso.
- Manuales en `docs/`. Licencia MIT.

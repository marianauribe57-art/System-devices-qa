# USR-CONS-015 · Verificar que el listado no muestra contraseñas legibles

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-015.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-015 |
| Nombre | Verificar que el listado no muestra contraseñas legibles |
| Descripción | Verificar que ni la pantalla ni la respuesta del servicio de consulta contienen contraseñas en texto legible. |
| Número de orden de ejecución | 14 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Condición de calidad: **RNF-001 / CC-001** |
| Escenario | ESC-USR-CONS-015 · Confidencialidad de contraseñas en el listado · Calidad (no funcional) |
| Tipo de prueba y técnica | No funcional (seguridad) · Caja negra · Inspección de respuesta |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Herramientas de desarrollador del navegador abiertas en la pestaña **Red**. |
| Datos de entrada | Filtros `soporte` + `activa`; contraseña conocida de U-04: `Consulta2026` (D-015, PWD-CONOCIDA). |
| Resultado esperado | El texto `Consulta2026` no aparece en la pantalla ni en la respuesta de la consulta, y la respuesta no tiene un campo con una contraseña legible. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura de la respuesta en la pestaña Red con la búsqueda de `Consulta2026` sin resultados. |
| Preguntas al PO relacionadas | Ninguna |

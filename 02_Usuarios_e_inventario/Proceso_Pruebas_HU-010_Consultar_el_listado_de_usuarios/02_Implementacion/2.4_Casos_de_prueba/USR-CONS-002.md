# USR-CONS-002 · Mantener los resultados al cambiar un filtro sin pulsar el botón de consulta

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-002.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-002 |
| Nombre | Mantener los resultados al cambiar un filtro sin pulsar el botón de consulta |
| Descripción | Verificar que cambiar un filtro sin aplicar la consulta no genera una nueva solicitud ni cambia los resultados. |
| Número de orden de ejecución | 4 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-01** |
| Escenario | ESC-USR-CONS-002 · Cambio de filtro sin pulsar el botón · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Herramientas de desarrollador del navegador abiertas en la pestaña **Red**. |
| Datos de entrada | Consulta inicial: `usuario` + `activa` (D-002A). Cambio sin aplicar: estado `inactiva` (D-002B). |
| Resultado esperado | Después de cambiar el estado a `inactiva` sin pulsar el botón, el listado sigue mostrando Andrea Bonilla, Bruno Cardona y Hernán Ibarra, y en la pestaña Red **no** aparece una nueva solicitud de consulta de usuarios. |
| Postcondición | Sin cambios en los datos; el filtro de estado muestra `inactiva` pero no está aplicado. |
| Evidencia requerida | Captura del listado tras el cambio y captura de la pestaña Red sin solicitud nueva. |
| Preguntas al PO relacionadas | PA-01 |

# USR-CONS-011 · Conservar los filtros al recargar la página

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-011.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-011 |
| Nombre | Conservar los filtros al recargar la página |
| Descripción | Verificar que al recargar la página se recuperan los filtros de la dirección y la consulta respeta esas condiciones. |
| Número de orden de ejecución | 11 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-06** |
| Escenario | ESC-USR-CONS-011 · Recarga de la página con filtros aplicados · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Consulta `usuario` + `inactiva` aplicada. |
| Datos de entrada | Filtros `usuario` + `inactiva`; acción: recargar con F5 (D-011). |
| Resultado esperado | Tras recargar, los controles muestran `usuario` e `inactiva` y el listado muestra solo a Camila Duarte. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura de la dirección y del listado antes y después de recargar. |
| Preguntas al PO relacionadas | PA-01 |

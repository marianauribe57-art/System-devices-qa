# USR-CONS-005 · Destacar la cuenta actual cuando forma parte del resultado

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-005.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-005 |
| Nombre | Destacar la cuenta actual cuando forma parte del resultado |
| Descripción | Verificar que la cuenta de la sesión aparece destacada cuando cumple los filtros, y que las demás cuentas no lo están. |
| Número de orden de ejecución | 7 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-03** |
| Escenario | ESC-USR-CONS-005 · Cuenta actual incluida en el resultado · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R1) |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Filtro rol: `soporte` · Filtro estado: `activa` (D-005). |
| Resultado esperado | El listado muestra Daniel Estrada y Elena Fuentes. La fila de Daniel Estrada tiene una marca visible que la distingue; la de Elena Fuentes no la tiene. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura del listado con la cuenta destacada. |
| Preguntas al PO relacionadas | PA-05 |

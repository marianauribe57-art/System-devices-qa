# USR-CONS-006 · Excluir la cuenta actual cuando no cumple los filtros

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-006.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-006 |
| Nombre | Excluir la cuenta actual cuando no cumple los filtros |
| Descripción | Verificar que la cuenta de la sesión no se agrega al resultado solo para destacarla cuando no cumple los filtros. |
| Número de orden de ejecución | 8 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-03** |
| Escenario | ESC-USR-CONS-006 · Cuenta actual fuera de los filtros · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R2) |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Filtro rol: `soporte` · Filtro estado: `inactiva` (D-006). |
| Resultado esperado | El listado muestra solo a Felipe Gómez. Daniel Estrada no aparece, aunque también es soporte, porque su estado es activa. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura del listado. |
| Preguntas al PO relacionadas | PA-01 |

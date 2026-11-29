# USR-CONS-009 · Informar listado vacío cuando los filtros no tienen coincidencias

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-009.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-009 |
| Nombre | Informar listado vacío cuando los filtros no tienen coincidencias |
| Descripción | Verificar que una consulta correcta sin coincidencias se informa como listado vacío y no como un fallo. |
| Número de orden de ejecución | 9 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-05** · RNF-004 |
| Escenario | ESC-USR-CONS-009 · Filtros sin coincidencias · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición + tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Filtro rol: `administrador` · Filtro estado: `inactiva` (D-009). |
| Resultado esperado | Se muestra un aviso de que el listado está vacío. No aparece un aviso de error ni la opción de reintentar. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura del aviso. |
| Preguntas al PO relacionadas | PA-01 |

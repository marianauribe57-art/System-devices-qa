# USR-CONS-010 · Informar error de consulta cuando el servicio falla

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-010.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-010 |
| Nombre | Informar error de consulta cuando el servicio falla |
| Descripción | Verificar que un fallo del servicio se comunica como error y no se presenta como ausencia de usuarios. |
| Número de orden de ejecución | 10 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-05** |
| Escenario | ESC-USR-CONS-010 · Fallo del servicio durante la consulta · Excepción (error path) |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Herramientas de desarrollador del navegador abiertas en la pestaña **Red**. Bloqueo de solicitudes (*Network request blocking*) disponible. |
| Datos de entrada | Filtros `usuario` + `activa`, con la solicitud al servicio de consulta bloqueada en el navegador (D-010). |
| Resultado esperado | Se muestra un aviso de error de consulta. **No** se muestra el aviso de listado vacío ni una lista sin filas como si la consulta hubiera sido correcta. |
| Postcondición | Sin cambios en los datos; se quita el bloqueo al terminar. |
| Evidencia requerida | Captura del aviso de error y de la solicitud bloqueada en la pestaña Red. |
| Preguntas al PO relacionadas | Ninguna |

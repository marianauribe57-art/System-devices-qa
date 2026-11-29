# USR-CONS-001 · Consultar usuarios filtrando por rol usuario y estado activa

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-001.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-001 |
| Nombre | Consultar usuarios filtrando por rol usuario y estado activa |
| Descripción | Verificar que, al seleccionar un rol y un estado y pulsar el botón de consulta, solo se muestran las cuentas que cumplen ambas condiciones. |
| Número de orden de ejecución | 3 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-01** · RNF-002 |
| Escenario | ESC-USR-CONS-001 · Consulta con rol y estado aplicados con el botón · Básico (happy path) |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Filtro rol: `usuario` · Filtro estado: `activa` (D-001). |
| Resultado esperado | El listado muestra exactamente 3 cuentas: Andrea Bonilla, Bruno Cardona y Hernán Ibarra. No aparecen Camila Duarte (inactiva) ni cuentas de soporte o administrador. |
| Postcondición | Las 8 cuentas siguen igual; la consulta no modificó datos. |
| Evidencia requerida | Captura del listado con los filtros visibles. |
| Preguntas al PO relacionadas | PA-01, PA-02, PA-04 |

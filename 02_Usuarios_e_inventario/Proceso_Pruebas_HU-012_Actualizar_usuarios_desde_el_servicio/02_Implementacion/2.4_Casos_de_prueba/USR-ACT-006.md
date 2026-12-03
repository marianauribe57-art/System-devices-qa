# USR-ACT-006 · Rechazar una actualización parcial vacía

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-006 |
| Nombre | Rechazar una actualización parcial vacía |
| Descripción | Verificar que el servicio rechaza una actualización parcial sin datos, informa la ausencia de cambios y no modifica el registro. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-04 |
| Escenario | ESC-USR-ACT-006 · Rechazar una actualización parcial vacía · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia y tabla de decisión |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-006 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-006 (actualización parcial de BA-006 sin ningún dato) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se rechaza la solicitud, se informa la ausencia de cambios y el registro no se modifica. |
| Postcondición | La cuenta BA-006 conserva su registro. |
| Evidencia requerida | Solicitud y respuesta; consulta de la cuenta antes y después. |

# SCR-USR-ACT-006 · Rechazar una actualización parcial vacía

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-006 |
| Descripción | Pasos y puntos de verificación para comprobar: rechazar una actualización parcial vacía. |
| Caso asociado | USR-ACT-006 · CA-HU-012-04 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-006 (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Enviar al servicio la solicitud de actualización parcial (sin datos) de la cuenta BA-006 con los datos D-006. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Revisar la respuesta a la solicitud con D-006. | Se rechaza la solicitud y se informa la ausencia de cambios. |
| 4 | Verificación | Consultar la cuenta BA-006 y compararla con el estado de referencia. | Coincide con el estado de referencia; no cambió. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

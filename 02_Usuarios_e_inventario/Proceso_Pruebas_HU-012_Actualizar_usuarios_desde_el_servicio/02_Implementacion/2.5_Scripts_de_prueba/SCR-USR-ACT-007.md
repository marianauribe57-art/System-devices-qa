# SCR-USR-ACT-007 · Rechazar la actualización de un usuario inexistente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-007 |
| Descripción | Pasos y puntos de verificación para comprobar: rechazar la actualización de un usuario inexistente. |
| Caso asociado | USR-ACT-007 · CA-HU-012-05 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar los usuarios registrados (forma según PA-03) y anotar la lista como referencia. | Lista de referencia anotada. |
| 2 | Paso | Enviar al servicio la solicitud de actualización completa con un identificador inexistente y los datos D-007A. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Revisar la respuesta a la solicitud con D-007A. | Se rechaza la solicitud y se informa que el usuario no existe. |
| 4 | Paso | Enviar al servicio la solicitud de actualización parcial con un identificador inexistente y los datos D-007B. | El servicio devuelve el resultado de la solicitud. |
| 5 | Verificación | Revisar la respuesta a la solicitud con D-007B. | Se rechaza la solicitud y se informa que el usuario no existe. |
| 6 | Verificación | Consultar de nuevo los usuarios registrados y compararlos con la lista de referencia. | No existe ninguna cuenta nueva ni ninguna cuenta existente cambió. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

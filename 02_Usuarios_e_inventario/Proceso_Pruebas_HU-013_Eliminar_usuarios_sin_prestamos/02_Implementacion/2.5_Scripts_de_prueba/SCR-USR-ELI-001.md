# SCR-USR-ELI-001 · Eliminar un usuario sin préstamos asociados

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-001 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que el servicio elimina una cuenta sin ningún préstamo y que deja de aparecer en el listado, sin afectar a los demás usuarios. |
| Caso asociado | [USR-ELI-001](../2.4_Casos_de_prueba/USR-ELI-001.md) · CA-HU-013-01 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-01 Andrea Bonilla, sin préstamos (D-001). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `usuario` y estado `activa` y pulsar el botón de consulta. | Aparecen Andrea Bonilla, Bruno Cardona, Camila Duarte, Elena Fuentes, Hernán Ibarra e Iván Jaramillo. |
| 2 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-01 Andrea Bonilla. | El servicio responde a la solicitud. |
| 3 | Verificación | Leer la respuesta del servicio. | La respuesta informa que la eliminación se realizó (sin inventar el texto: se registra tal como aparezca). |
| 4 | Paso | Volver a pulsar el botón de consulta con rol `usuario` y estado `activa`. | Se muestra el nuevo resultado. |
| 5 | Verificación | Revisar el listado. | Andrea Bonilla **no** aparece; siguen Bruno, Camila, Elena, Hernán e Iván. |
| 6 | Verificación | Consultar el historial de Elena Fuentes (RF-022). | Sigue apareciendo P-01 (EQ-01), igual que en 2.3: eliminar a Andrea no tocó préstamos ajenos. |

**Estado final esperado:** U-01 eliminada. Quedan 8 usuarios y los 9 préstamos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del servicio en Postman y capturas del listado antes y después.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

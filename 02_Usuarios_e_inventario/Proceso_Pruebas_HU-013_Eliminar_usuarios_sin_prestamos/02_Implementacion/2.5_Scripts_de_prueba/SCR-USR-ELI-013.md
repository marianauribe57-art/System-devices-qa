# SCR-USR-ELI-013 · Relacionar el aviso de un rechazo con su registro de operaciones

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-013 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la respuesta de una eliminación rechazada permite identificarla y relacionar el aviso con su registro (RNF-008 / CC-014–015). |
| Caso asociado | [USR-ELI-013](../2.4_Casos_de_prueba/USR-ELI-013.md) · RNF-008 / CC-014–015 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-05 Elena Fuentes, con P-01 activo (D-013). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-05 Elena Fuentes. | La operación se rechaza. |
| 2 | Verificación | Revisar la respuesta completa (cuerpo y encabezados) en Postman. | Hay un dato que identifica la operación; se anota tal como aparezca. |
| 3 | Paso | Buscar ese identificador en el registro de operaciones. | Se encuentra una entrada. |
| 4 | Verificación | Leer la entrada del registro. | Indica la acción (eliminar usuario), el resultado (rechazada) y la duración, y corresponde al aviso recibido. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del rechazo con el identificador; captura de la entrada del registro.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

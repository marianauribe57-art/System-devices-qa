# SCR-USR-ELI-012 · Identificar en el registro de operaciones una eliminación aceptada

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-012 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la respuesta de una eliminación aceptada permite identificar la operación y relacionarla con su registro de acción, resultado y duración (RNF-008 / CC-014). |
| Caso asociado | [USR-ELI-012](../2.4_Casos_de_prueba/USR-ELI-012.md) · RNF-008 / CC-014 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-04 Daniel Estrada, sin préstamos (D-012). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-04 Daniel Estrada. | La eliminación se realiza. |
| 2 | Verificación | Revisar la respuesta completa (cuerpo y encabezados) en Postman. | Hay un dato que identifica la operación; se anota tal como aparezca. |
| 3 | Paso | Buscar ese identificador en el registro de operaciones. | Se encuentra una entrada. |
| 4 | Verificación | Leer la entrada del registro. | Indica la acción (eliminar usuario), el resultado (aceptada) y la duración. |

**Estado final esperado:** U-04 eliminado.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta con el identificador; captura de la entrada del registro.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

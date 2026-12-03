# SCR-USR-ELI-008 · Informar que la cuenta no existe al eliminar dos veces el mismo usuario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-008 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que una segunda solicitud sobre una cuenta ya eliminada se informa como usuario inexistente y no afecta a otros usuarios. |
| Caso asociado | [USR-ELI-008](../2.4_Casos_de_prueba/USR-ELI-008.md) · CA-HU-013-04 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-02 Bruno Cardona, sin préstamos (D-008). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-02 Bruno Cardona. | El servicio responde a la solicitud. |
| 2 | Verificación | Leer la respuesta. | La eliminación se realizó. |
| 3 | Paso | Enviar **otra vez** la misma solicitud con el identificador de U-02. | El servicio responde a la solicitud. |
| 4 | Verificación | Leer la segunda respuesta. | Se informa que la cuenta no existe (como en el caso 007); no se informa otra eliminación. |
| 5 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `usuario` y estado `activa` y pulsar el botón de consulta. | Bruno Cardona no aparece; las demás cuentas `usuario` siguen. |

**Estado final esperado:** U-02 eliminado. Los demás usuarios y los 9 préstamos sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (las dos respuestas del servicio; captura del listado al final.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

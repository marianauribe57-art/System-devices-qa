# SCR-USR-ELI-007 · Informar que el usuario no existe al eliminar con un identificador sin cuenta

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-007 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, si el identificador no corresponde a ninguna cuenta, se informa la situación y no se modifica ningún usuario ni préstamo. |
| Caso asociado | [USR-ELI-007](../2.4_Casos_de_prueba/USR-ELI-007.md) · CA-HU-013-04 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: ID-INEXISTENTE: identificador con el mismo formato que los de 2.3, que no está asignado a ninguna cuenta (D-007). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar en la aplicación web el listado `usuario` + `activa` y el listado `soporte` + `activa`, y contar las cuentas. | 6 cuentas `usuario` y 2 `soporte` (más Gloria, `administrador`): 9 en total. |
| 2 | Paso | Confirmar que ID-INEXISTENTE no corresponde a ninguna de las 9 cuentas de 2.3. | ID-INEXISTENTE no está en la tabla de identificadores. |
| 3 | Paso | Enviar en Postman la solicitud de eliminación con ID-INEXISTENTE. | El servicio responde a la solicitud. |
| 4 | Verificación | Leer la respuesta del servicio. | Se informa que la cuenta no existe (texto o código registrados tal como aparezcan, PA-03), distinto del rechazo por préstamos. |
| 5 | Verificación | Repetir las consultas del paso 1. | Siguen las mismas 9 cuentas. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del servicio; capturas del listado antes y después.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

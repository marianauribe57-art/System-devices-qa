# SCR-USR-ELI-010 · Conservar la eliminación después de reiniciar el servicio

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-010 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que una eliminación aceptada se mantiene en las consultas después del reinicio del servicio (RNF-003 / CC-004). |
| Caso asociado | [USR-ELI-010](../2.4_Casos_de_prueba/USR-ELI-010.md) · RNF-003 / CC-004 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-03 Camila Duarte, sin préstamos (D-010). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-03 Camila Duarte. | La eliminación se realiza. |
| 2 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `usuario` y estado `activa` y pulsar el botón de consulta. | Camila Duarte no aparece. |
| 3 | Paso | Pedir al responsable del ambiente que reinicie el servicio y anotar la hora. | El servicio vuelve a estar disponible. |
| 4 | Paso | Iniciar sesión otra vez con U-07 si el reinicio la cerró. | Sesión de consulta abierta. |
| 5 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `usuario` y estado `activa` y pulsar el botón de consulta. | Camila Duarte **sigue sin aparecer** después del reinicio. |

**Estado final esperado:** U-03 eliminada.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta de la eliminación; constancia del reinicio (hora); captura del listado después del reinicio.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

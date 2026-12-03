# SCR-USR-ELI-011 · Conservar el usuario y su historial después de un rechazo y un reinicio

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-011 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que un rechazo no modifica registros y que, tras reiniciar el servicio, usuario, préstamo y equipo siguen iguales (RNF-003 / CC-006). |
| Caso asociado | [USR-ELI-011](../2.4_Casos_de_prueba/USR-ELI-011.md) · RNF-003 / CC-006 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-06 Felipe Gómez, con P-02 vencido del equipo EQ-02 (D-011). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el historial de Felipe Gómez y el equipo EQ-02, y anotar lo que muestran. | P-02 vencido; EQ-02 con su información actual. |
| 2 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-06 Felipe Gómez. | La operación se rechaza. |
| 3 | Paso | Pedir al responsable del ambiente que reinicie el servicio y anotar la hora (puede ser el mismo reinicio del caso 010). | El servicio vuelve a estar disponible. |
| 4 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `soporte` y estado `activa` y pulsar el botón de consulta. | Felipe Gómez **sigue** en el listado. |
| 5 | Verificación | Consultar otra vez el historial de Felipe y el equipo EQ-02. | Igual que en el paso 1. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del rechazo; constancia del reinicio; capturas del historial y del equipo después del reinicio.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

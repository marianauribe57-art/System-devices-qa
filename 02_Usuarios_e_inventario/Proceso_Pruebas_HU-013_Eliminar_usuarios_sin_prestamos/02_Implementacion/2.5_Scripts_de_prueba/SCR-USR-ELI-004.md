# SCR-USR-ELI-004 · Rechazar la eliminación de un usuario con un solo préstamo devuelto

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-004 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar el valor límite: con un único préstamo, aunque esté devuelto, la cuenta no se elimina y se conserva su historial. |
| Caso asociado | [USR-ELI-004](../2.4_Casos_de_prueba/USR-ELI-004.md) · CA-HU-013-03 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-07 Gloria Herrera, con el préstamo devuelto P-03 del equipo EQ-03 (D-004). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el historial de Gloria Herrera (RF-022) y anotar lo que muestra. | Historial con un solo préstamo: P-03 devuelto. |
| 2 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-07 Gloria Herrera. | El servicio responde a la solicitud. |
| 3 | Verificación | Leer la respuesta del servicio. | La operación se **rechaza** aunque Gloria no tiene préstamos en curso. |
| 4 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `administrador` y estado `activa` y pulsar el botón de consulta. | Gloria Herrera **sigue** en el listado (la sesión de U-07 sigue funcionando). |
| 5 | Verificación | Consultar otra vez el historial de Gloria. | P-03 sigue devuelto, igual que en el paso 1. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del rechazo; capturas del historial antes y después.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

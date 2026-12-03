# SCR-USR-ELI-002 · Rechazar la eliminación de un usuario con un préstamo activo

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-002 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que un préstamo activo impide eliminar la cuenta, que se explica la restricción y que se conservan usuario, préstamo y equipo. |
| Caso asociado | [USR-ELI-002](../2.4_Casos_de_prueba/USR-ELI-002.md) · CA-HU-013-02 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-05 Elena Fuentes, con el préstamo activo P-01 del equipo EQ-01 (D-002). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el historial de Elena Fuentes (RF-022) y el equipo EQ-01 en el inventario, y anotar lo que muestran. | Historial con P-01 activo; EQ-01 con su información actual. |
| 2 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-05 Elena Fuentes. | El servicio responde a la solicitud. |
| 3 | Verificación | Leer la respuesta del servicio. | La operación se **rechaza** y la respuesta explica la restricción por préstamos (texto registrado tal como aparezca, PA-02). |
| 4 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `usuario` y estado `activa` y pulsar el botón de consulta. | Elena Fuentes **sigue** en el listado. |
| 5 | Verificación | Consultar otra vez el historial de Elena y el equipo EQ-01. | Mismo préstamo P-01 activo y misma información de EQ-01 que en el paso 1. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del rechazo en Postman; capturas del listado, del historial y del equipo antes y después.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

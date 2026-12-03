# SCR-USR-ELI-003 · Rechazar la eliminación de un usuario con un préstamo vencido

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-003 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que un préstamo vencido también impide eliminar la cuenta y que el préstamo sigue vencido. |
| Caso asociado | [USR-ELI-003](../2.4_Casos_de_prueba/USR-ELI-003.md) · CA-HU-013-02 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-06 Felipe Gómez, con el préstamo vencido P-02 del equipo EQ-02 (D-003). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el historial de Felipe Gómez (RF-022) y el equipo EQ-02, y anotar lo que muestran. | Historial con P-02 vencido; EQ-02 con su información actual. |
| 2 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-06 Felipe Gómez. | El servicio responde a la solicitud. |
| 3 | Verificación | Leer la respuesta del servicio. | La operación se **rechaza** y se explica la restricción por préstamos. |
| 4 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `soporte` y estado `activa` y pulsar el botón de consulta. | Felipe Gómez **sigue** en el listado. |
| 5 | Verificación | Consultar otra vez el historial de Felipe y el equipo EQ-02. | P-02 sigue **vencido** y EQ-02 igual que en el paso 1. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del rechazo; capturas del historial y del equipo antes y después.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

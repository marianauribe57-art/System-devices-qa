# SCR-USR-ELI-005 · Rechazar la eliminación de un usuario que devolvió todos sus préstamos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-005 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar la regla 20 y la regla 21: haber devuelto todos los equipos no habilita la eliminación y no se borran préstamos para permitirla. |
| Caso asociado | [USR-ELI-005](../2.4_Casos_de_prueba/USR-ELI-005.md) · CA-HU-013-03 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: U-08 Hernán Ibarra, con los préstamos devueltos P-04, P-05 y P-06 (D-005). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el historial de Hernán Ibarra (RF-022) y contar sus préstamos. | 3 préstamos: P-04, P-05 y P-06, todos devueltos. |
| 2 | Paso | Enviar en Postman la solicitud de eliminación al servicio de gestión de usuarios con el identificador de U-08 Hernán Ibarra. | El servicio responde a la solicitud. |
| 3 | Verificación | Leer la respuesta del servicio. | La operación se **rechaza**. |
| 4 | Verificación | En la aplicación web (sesión de U-07), abrir **Usuarios**, seleccionar rol `usuario` y estado `activa` y pulsar el botón de consulta. | Hernán Ibarra **sigue** en el listado. |
| 5 | Verificación | Consultar otra vez el historial de Hernán y contar sus préstamos. | Siguen los **3** préstamos devueltos: no se borró ninguno (regla 21). |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (respuesta del rechazo; capturas del historial antes y después con los 3 préstamos.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

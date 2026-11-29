# SCR-USR-CONS-008 · Rechazar la solicitud directa al servicio de consulta sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-008 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que el servicio comprueba la sesión aunque se le llame directamente, sin pasar por el menú, y que el rechazo no modifica registros. |
| Caso asociado | [USR-CONS-008](../2.4_Casos_de_prueba/USR-CONS-008.md) · CA-HU-010-04 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Solicitud desde Postman al servicio de consulta de usuarios, **sin** credenciales de sesión, con rol `usuario` y estado `activa` (D-008). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Con la sesión de U-04, consultar cada combinación de rol y estado y contar las cuentas. | Hay 8 cuentas con los mismos datos de [2.3](../2.3_Datos_de_prueba.md). |
| 2 | Paso | Con la sesión de U-04 en el navegador, copiar de la pestaña **Red** la credencial de sesión que el navegador envía en la solicitud de consulta de usuarios y añadirla en Postman (no se especifica su nombre: la ficha no lo dice). Enviar desde Postman la consulta con rol `administrador` y estado `inactiva`. | El servicio responde con un listado vacío. |
| 3 | Verificación | Anotar el código y el cuerpo de esa respuesta vacía. | Queda registrada como **referencia de listado vacío**. |
| 4 | Paso | Cerrar la sesión. En Postman, crear una solicitud a la dirección del servicio de consulta de usuarios registrada en 2.6, con filtros rol `usuario` y estado `activa` y **sin** credenciales de sesión. | La solicitud queda lista. |
| 5 | Paso | Enviar la solicitud. | El servicio responde. |
| 6 | Verificación | Revisar el cuerpo de la respuesta. | No contiene datos de ninguna cuenta. |
| 7 | Verificación | Comparar el código y el mensaje con la referencia del paso 3. | La respuesta sin sesión es distinta de la respuesta vacía anotada y su mensaje se refiere a la sesión o al acceso; se anotan tal como aparecen (la ficha no los especifica). |
| 8 | Paso | Iniciar sesión con U-04 y repetir la verificación del paso 1. | — |
| 9 | Verificación | Comparar con el paso 1. | Siguen las 8 cuentas sin cambios. |

**Estado final esperado:** Las 8 cuentas siguen igual (verificado con una consulta autenticada antes y después).

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de la solicitud y la respuesta en Postman; captura de la consulta antes y después.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

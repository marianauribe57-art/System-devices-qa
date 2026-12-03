# SCR-USR-ELI-009 · Informar la situación al eliminar con un identificador vacío o no válido

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-009 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que una solicitud sin identificador o con un formato no válido se informa y no elimina a ningún usuario. |
| Caso asociado | [USR-ELI-009](../2.4_Casos_de_prueba/USR-ELI-009.md) · CA-HU-013-04 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: ID-VACIO (D-009A) e ID-MAL-FORMADO (D-009B). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Enviar en Postman la solicitud de eliminación con el identificador vacío (ID-VACIO). | El servicio responde a la solicitud. |
| 2 | Verificación | Leer la respuesta. | Se informa la situación (texto o código registrados tal como aparezcan); no se confirma ninguna eliminación. |
| 3 | Paso | Enviar la solicitud con ID-MAL-FORMADO. | El servicio responde a la solicitud. |
| 4 | Verificación | Leer la respuesta. | Se informa la situación; no se confirma ninguna eliminación. |
| 5 | Verificación | Consultar en la aplicación web los listados `usuario`, `soporte` y `administrador` con estado `activa`. | Siguen las 9 cuentas de 2.3. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (las dos respuestas del servicio; captura del listado al final.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

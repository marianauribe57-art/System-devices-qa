# SCR-USR-CRE-003 · Rechazar identificador duplicado

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/USR-CRE-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CRE-003 |
| Descripción | Pasos y verificaciones para rechazar identificador duplicado. |
| Caso asociado | USR-CRE-003 · criterio propuesto CA-HU-011-03 |
| Antes de empezar | Confirmar endpoint, contrato, permisos, ambiente, datos ficticios y precondiciones del caso. |

> Un paso = una acción. No registrar resultados reales hasta ejecutar.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Crear o localizar previamente un usuario con identificador ficticio único. | Existe exactamente un registro previo para ese identificador. |
| 2 | Paso | Preparar una segunda solicitud con el mismo identificador. | La solicitud mantiene el identificador duplicado. |
| 3 | Paso | Enviar la segunda solicitud al servicio. | El servicio recibe la solicitud. |
| 4 | Paso | Consultar los registros asociados al identificador. | La consulta devuelve el estado actual sin modificarlo. |
| 5 | Verificación | Revisar la respuesta del servicio. | El servicio comunica rechazo por duplicidad según contrato. |
| 6 | Verificación | Contar los registros con ese identificador. | Permanece un solo registro; no se creó duplicado. |

**Al terminar:** registrar Pasó / Falló / Bloqueado solo después de una corrida real en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

# SCR-USR-ACT-001 · Actualizar completamente un usuario con datos válidos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-001 |
| Descripción | Pasos y puntos de verificación para comprobar: actualizar completamente un usuario con datos válidos. |
| Caso asociado | USR-ACT-001 · CA-HU-012-01 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-001 (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Enviar al servicio la solicitud de actualización completa de la cuenta BA-001 con los datos D-001. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Revisar la respuesta a la solicitud con D-001. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 4 | Verificación | Consultar la cuenta BA-001. | La consulta muestra el nombre, el correo y el rol de D-001 y no muestra la contraseña. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

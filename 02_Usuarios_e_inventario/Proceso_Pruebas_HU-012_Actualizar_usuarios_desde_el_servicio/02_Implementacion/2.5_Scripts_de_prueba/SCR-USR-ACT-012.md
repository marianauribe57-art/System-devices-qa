# SCR-USR-ACT-012 · Rechazar contraseña sin mayúscula, minúscula o número

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-012 |
| Descripción | Pasos y puntos de verificación para comprobar: rechazar contraseña sin mayúscula, minúscula o número. |
| Caso asociado | USR-ACT-012 · CA-HU-012-06 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-012 (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-012 con los datos D-012A. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Revisar la respuesta a la solicitud con D-012A. | Se rechaza la solicitud y se informa la validación incumplida de la contraseña. |
| 4 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-012 con los datos D-012B. | El servicio devuelve el resultado de la solicitud. |
| 5 | Verificación | Revisar la respuesta a la solicitud con D-012B. | Se rechaza la solicitud y se informa la validación incumplida de la contraseña. |
| 6 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-012 con los datos D-012C. | El servicio devuelve el resultado de la solicitud. |
| 7 | Verificación | Revisar la respuesta a la solicitud con D-012C. | Se rechaza la solicitud y se informa la validación incumplida de la contraseña. |
| 8 | Verificación | Consultar la cuenta BA-012 y compararla con el estado de referencia. | Coincide con el estado de referencia; no cambió. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

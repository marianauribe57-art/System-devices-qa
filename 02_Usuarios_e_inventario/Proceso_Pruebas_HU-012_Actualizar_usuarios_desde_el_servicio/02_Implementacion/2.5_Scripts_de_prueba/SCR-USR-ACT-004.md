# SCR-USR-ACT-004 · Actualizar la contraseña con 8 y con 72 caracteres

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-004 |
| Descripción | Pasos y puntos de verificación para comprobar: actualizar la contraseña con 8 y con 72 caracteres. |
| Caso asociado | USR-ACT-004 · CA-HU-012-02 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-004 (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-004 con los datos D-004A. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Revisar la respuesta a la solicitud con D-004A. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 4 | Verificación | Consultar la cuenta BA-004. | El nombre, el correo y el rol coinciden con el estado de referencia; no se muestra la contraseña. |
| 5 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-004 con los datos D-004B. | El servicio devuelve el resultado de la solicitud. |
| 6 | Verificación | Revisar la respuesta a la solicitud con D-004B. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 7 | Verificación | Consultar la cuenta BA-004. | El nombre, el correo y el rol coinciden con el estado de referencia; no se muestra la contraseña. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

# SCR-USR-ACT-002 · Actualizar parcialmente un usuario conservando los datos no enviados

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-002 |
| Descripción | Pasos y puntos de verificación para comprobar: actualizar parcialmente un usuario conservando los datos no enviados. |
| Caso asociado | USR-ACT-002 · CA-HU-012-02 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-002A (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Consultar la cuenta BA-002B (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 3 | Paso | Consultar la cuenta BA-002C (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 4 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-002A con los datos D-002A. | El servicio devuelve el resultado de la solicitud. |
| 5 | Verificación | Revisar la respuesta a la solicitud con D-002A. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 6 | Verificación | Consultar la cuenta BA-002A. | El nombre es el de D-002A; el correo y el rol coinciden con el estado de referencia. |
| 7 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-002B con los datos D-002B. | El servicio devuelve el resultado de la solicitud. |
| 8 | Verificación | Revisar la respuesta a la solicitud con D-002B. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 9 | Verificación | Consultar la cuenta BA-002B. | El correo y el rol son los de D-002B; el nombre coincide con el estado de referencia. |
| 10 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-002C con los datos D-002C. | El servicio devuelve el resultado de la solicitud. |
| 11 | Verificación | Revisar la respuesta a la solicitud con D-002C. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 12 | Verificación | Consultar la cuenta BA-002C. | El nombre, el correo y el rol coinciden con el estado de referencia; la consulta no muestra la contraseña. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

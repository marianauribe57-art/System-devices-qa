# SCR-USR-ACT-015 · Verificar que los cambios aceptados permanecen tras reiniciar el servicio

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-015 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que los cambios aceptados permanecen tras reiniciar el servicio. |
| Caso asociado | USR-ACT-015 · RNF-003 / CC-___ |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-015A (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Consultar la cuenta BA-015B (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 3 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-015A con los datos D-015A. | El servicio devuelve el resultado de la solicitud. |
| 4 | Verificación | Revisar la respuesta a la solicitud con D-015A. | La solicitud se acepta y la respuesta no contiene la contraseña. |
| 5 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-015A con los datos D-015B. | El servicio devuelve el resultado de la solicitud. |
| 6 | Verificación | Revisar la respuesta a la solicitud con D-015B. | Se rechaza la solicitud y se informa la duplicidad del correo. |
| 7 | Paso | Solicitar al equipo de desarrollo el reinicio del servicio y esperar a que esté disponible (PA-09). | El servicio vuelve a estar disponible. |
| 8 | Verificación | Consultar la cuenta BA-015A. | El nombre es el de D-015A y el correo coincide con el estado de referencia. |
| 9 | Verificación | Consultar la cuenta BA-015B y compararla con el estado de referencia. | Coincide con el estado de referencia; no cambió. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

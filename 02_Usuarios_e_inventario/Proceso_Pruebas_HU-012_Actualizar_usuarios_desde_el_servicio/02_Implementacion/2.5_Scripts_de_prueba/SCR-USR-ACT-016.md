# SCR-USR-ACT-016 · Verificar que la respuesta permite identificar la atención

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-016 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la respuesta permite identificar la atención. |
| Caso asociado | USR-ACT-016 · RNF-008 / CC-014 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-016 (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-016 con los datos D-016. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Revisar la respuesta en busca del identificador de la atención (PA-10). | La respuesta incluye un identificador de la atención. |
| 4 | Verificación | Con ese identificador, localizar el registro de acción, resultado y duración (PA-10). | El registro corresponde a la solicitud de D-016. |
| 5 | Verificación | Buscar la contraseña en la respuesta y en el registro. | La contraseña no aparece en ninguno de los dos. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

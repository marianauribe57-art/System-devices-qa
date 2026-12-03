# SCR-USR-ACT-014 · Verificar que la contraseña no se revela al actualizar

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ACT-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ACT-014 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la contraseña no se revela al actualizar. |
| Caso asociado | USR-ACT-014 · RNF-001 / CC-001 |
| Antes de empezar | Confirmar precondiciones y datos del caso. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar la cuenta BA-014 (forma según PA-03) y anotar su identificador, nombre, correo y rol como estado de referencia. | Estado de referencia anotado. |
| 2 | Paso | Enviar al servicio la solicitud de actualización parcial de la cuenta BA-014 con los datos D-014. | El servicio devuelve el resultado de la solicitud. |
| 3 | Verificación | Buscar la contraseña de D-014 en la respuesta de la actualización. | La contraseña no aparece en texto legible. |
| 4 | Verificación | Consultar la cuenta BA-014 y buscar la contraseña de D-014 en el resultado. | La contraseña no aparece en la consulta. |
| 5 | Verificación | Revisar la información almacenada de la cuenta BA-014 (con apoyo del equipo de desarrollo, PA-09). | La contraseña no aparece en texto legible. |

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

# SCR-USR-CONS-011 · Conservar los filtros al recargar la página

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-011 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que al recargar la página se recuperan los filtros de la dirección y la consulta respeta esas condiciones. |
| Caso asociado | [USR-CONS-011](../2.4_Casos_de_prueba/USR-CONS-011.md) · CA-HU-010-06 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtros `usuario` + `inactiva`; acción: recargar con F5 (D-011). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `usuario` y estado `inactiva`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Revisar el listado y la dirección de la página. | Solo aparece Camila Duarte; se anota la dirección. |
| 6 | Paso | Recargar la página con F5. | La página se vuelve a cargar. |
| 7 | Verificación | Revisar los filtros. | Muestran rol `usuario` y estado `inactiva`. |
| 8 | Verificación | Revisar el listado. | Solo aparece Camila Duarte. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de la dirección y del listado antes y después de recargar.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

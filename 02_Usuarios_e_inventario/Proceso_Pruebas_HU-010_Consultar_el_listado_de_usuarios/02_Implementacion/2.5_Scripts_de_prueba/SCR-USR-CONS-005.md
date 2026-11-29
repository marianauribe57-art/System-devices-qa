# SCR-USR-CONS-005 · Destacar la cuenta actual cuando forma parte del resultado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-005 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la cuenta de la sesión aparece destacada cuando cumple los filtros, y que las demás cuentas no lo están. |
| Caso asociado | [USR-CONS-005](../2.4_Casos_de_prueba/USR-CONS-005.md) · CA-HU-010-03 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtro rol: `soporte` · Filtro estado: `activa` (D-005). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `soporte` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Contar las filas. | Hay 2 filas: Daniel Estrada y Elena Fuentes. |
| 6 | Verificación | Revisar la fila de Daniel Estrada. | Tiene una marca visible que la distingue como la cuenta actual. |
| 7 | Verificación | Revisar la fila de Elena Fuentes. | No tiene esa marca. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura del listado con la cuenta destacada.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

# SCR-USR-CONS-006 · Excluir la cuenta actual cuando no cumple los filtros

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-006 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la cuenta de la sesión no se agrega al resultado solo para destacarla cuando no cumple los filtros. |
| Caso asociado | [USR-CONS-006](../2.4_Casos_de_prueba/USR-CONS-006.md) · CA-HU-010-03 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtro rol: `soporte` · Filtro estado: `inactiva` (D-006). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `soporte` y estado `inactiva`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Contar las filas. | Hay 1 fila: Felipe Gómez. |
| 6 | Verificación | Buscar a Daniel Estrada en el listado. | Daniel Estrada no aparece. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura del listado.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

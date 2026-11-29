# SCR-USR-CONS-012 · Recuperar los filtros al abrir el enlace filtrado en otra pestaña

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-012 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que al abrir la dirección filtrada en otra pestaña se recuperan los mismos filtros y resultados. |
| Caso asociado | [USR-CONS-012](../2.4_Casos_de_prueba/USR-CONS-012.md) · CA-HU-010-06 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Dirección copiada con filtros `soporte` + `inactiva`, abierta en una pestaña nueva del mismo navegador (D-012). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `soporte` y estado `inactiva`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Paso | Copiar la dirección de la página. | La dirección queda copiada. |
| 6 | Paso | Abrir una pestaña nueva del mismo navegador y pegar la dirección. | Se carga la pantalla Usuarios. |
| 7 | Verificación | Revisar los filtros de la pestaña nueva. | Muestran rol `soporte` y estado `inactiva`. |
| 8 | Verificación | Revisar el listado de la pestaña nueva. | Solo aparece Felipe Gómez. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de ambas pestañas con la misma dirección.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

# SCR-USR-CONS-015 · Verificar que el listado no muestra contraseñas legibles

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-015 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que ni la pantalla ni la respuesta del servicio de consulta contienen contraseñas en texto legible. |
| Caso asociado | [USR-CONS-015](../2.4_Casos_de_prueba/USR-CONS-015.md) · RNF-001 / CC-001 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtros `soporte` + `activa`; contraseña conocida de U-04: `Consulta2026` (D-015, PWD-CONOCIDA). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Abrir las herramientas de desarrollador (F12) en la pestaña **Red**. | La pestaña Red está activa. |
| 4 | Paso | Seleccionar rol `soporte` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 5 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 6 | Verificación | Buscar `Consulta2026` en la pantalla con Ctrl + F. | No hay coincidencias. |
| 7 | Paso | Abrir la respuesta de la solicitud de consulta de usuarios en la pestaña Red. | Se ve el contenido de la respuesta. |
| 8 | Verificación | Buscar `Consulta2026` en la respuesta. | No hay coincidencias. |
| 9 | Verificación | Revisar los campos de cada cuenta en la respuesta. | Ningún campo contiene una contraseña legible. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de la respuesta en la pestaña Red con la búsqueda de `Consulta2026` sin resultados.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

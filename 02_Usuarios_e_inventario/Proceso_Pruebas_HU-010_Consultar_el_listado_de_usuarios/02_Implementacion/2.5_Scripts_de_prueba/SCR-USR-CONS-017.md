# SCR-USR-CONS-017 · Identificar controles y avisos con lector de pantalla

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-017.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-017 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que el lector de pantalla anuncia las etiquetas de los controles, la carga, la cuenta destacada y el listado vacío. |
| Caso asociado | [USR-CONS-017](../2.4_Casos_de_prueba/USR-CONS-017.md) · RNF-004 / CC-008 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Consulta `soporte` + `activa` y luego `administrador` + `inactiva` (D-017). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Activar NVDA y abrir **Usuarios**. | NVDA lee la pantalla. |
| 3 | Verificación | Recorrer los controles con Tab. | NVDA lee la etiqueta de rol, estado, botón de consulta, campo y sentido del orden. |
| 4 | Paso | Seleccionar rol `soporte` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 5 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 6 | Verificación | Escuchar al enviar la consulta. | NVDA anuncia la carga y el resultado. |
| 7 | Verificación | Recorrer las filas del listado. | NVDA indica que la fila de Daniel Estrada es la cuenta actual. |
| 8 | Paso | Seleccionar rol `administrador` y estado `inactiva` y pulsar el botón de consulta. | Se envía la consulta. |
| 9 | Verificación | Escuchar el resultado. | NVDA anuncia que el listado está vacío. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (registro de lo que lee NVDA (visor de voz) o grabación de audio.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

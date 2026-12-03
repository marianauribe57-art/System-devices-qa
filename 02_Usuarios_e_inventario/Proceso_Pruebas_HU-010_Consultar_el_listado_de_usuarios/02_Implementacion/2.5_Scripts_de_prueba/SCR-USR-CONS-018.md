# SCR-USR-CONS-018 · Leer y operar el listado en computador y en teléfono móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-018.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-018 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que el listado y sus controles se leen y se usan en ambos tamaños de pantalla. |
| Caso asociado | [USR-CONS-018](../2.4_Casos_de_prueba/USR-CONS-018.md) · RNF-005 / CC-010 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Consulta `usuario` + `activa`, orden por nombre ascendente, en 1366 × 768 (TAM-PC) y en 375 × 812 (TAM-MOV) (D-018). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Ajustar la ventana a 1366 × 768 y abrir **Usuarios**. | Se muestra la pantalla. |
| 3 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Paso | Elegir orden por `nombre`, `ascendente`. | El listado se reordena. |
| 6 | Verificación | Leer los datos y los controles. | Se leen las 3 cuentas completas y todos los controles, sin texto cortado. |
| 7 | Paso | Activar el modo dispositivo (Ctrl + Shift + M) en 375 × 812 y recargar. | Se ve la versión para móvil. |
| 8 | Paso | Repetir la consulta `usuario` + `activa` y el orden por nombre. | El listado se muestra. |
| 9 | Verificación | Leer los datos y usar los controles. | Se leen las 3 cuentas y se pueden usar filtros, orden y botón; ninguna acción queda oculta. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura en cada tamaño.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

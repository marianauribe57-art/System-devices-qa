# SCR-USR-CONS-020 · Solicitar inicio de sesión cuando la sesión deja de estar vigente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-020.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-020 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, después de cerrar la sesión, volver a la pantalla Usuarios (con Atrás o recargando) no muestra cuentas y solicita iniciar sesión. |
| Caso asociado | [USR-CONS-020](../2.4_Casos_de_prueba/USR-CONS-020.md) · CA-HU-010-04 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Consulta `usuario` + `activa` con sesión; luego **cerrar sesión** y volver a Usuarios con el botón Atrás y después recargando (D-020). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Revisar el listado. | Aparecen Andrea, Bruno y Hernán. |
| 6 | Paso | Cerrar la sesión desde la aplicación. | La sesión se cierra. |
| 7 | Paso | Pulsar el botón **Atrás** del navegador hasta volver a la dirección de Usuarios. | Se carga la dirección de Usuarios. |
| 8 | Verificación | Revisar la pantalla. | No se muestra ninguna cuenta y se solicita iniciar sesión. |
| 9 | Paso | Recargar la página con F5. | La página se vuelve a cargar. |
| 10 | Verificación | Revisar la pantalla. | No se muestra ninguna cuenta y se solicita iniciar sesión. |

**Estado final esperado:** Las 8 cuentas siguen igual; no queda sesión iniciada.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura después de Atrás y después de recargar.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

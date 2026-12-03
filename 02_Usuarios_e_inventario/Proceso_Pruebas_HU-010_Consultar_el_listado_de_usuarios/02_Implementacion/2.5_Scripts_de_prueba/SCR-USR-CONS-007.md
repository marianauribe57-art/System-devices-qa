# SCR-USR-CONS-007 · Solicitar inicio de sesión al abrir Usuarios sin sesión vigente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-007 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que sin sesión vigente no se muestran cuentas y se solicita iniciar sesión. |
| Caso asociado | [USR-CONS-007](../2.4_Casos_de_prueba/USR-CONS-007.md) · CA-HU-010-04 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Sin sesión. Acción: abrir la pantalla Usuarios desde el menú o escribiendo su dirección (D-007). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir una ventana privada nueva del navegador. | No hay sesión iniciada en Device Systems. |
| 2 | Paso | Abrir la pantalla **Usuarios** escribiendo su dirección o desde el menú, si la opción está visible. | La aplicación responde. |
| 3 | Verificación | Revisar la pantalla. | No se muestra ninguna cuenta. |
| 4 | Verificación | Revisar el mensaje o la pantalla mostrada. | Se solicita iniciar sesión. |

**Estado final esperado:** Las 8 cuentas siguen igual; no hay sesión iniciada.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de la pantalla resultante.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

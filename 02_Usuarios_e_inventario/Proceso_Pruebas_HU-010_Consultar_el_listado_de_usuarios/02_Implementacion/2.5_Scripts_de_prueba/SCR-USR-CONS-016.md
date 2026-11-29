# SCR-USR-CONS-016 · Operar filtros, orden y botón de consulta solo con teclado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-016 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que todos los controles del listado se alcanzan y se operan sin ratón. |
| Caso asociado | [USR-CONS-016](../2.4_Casos_de_prueba/USR-CONS-016.md) · RNF-004 / CC-007 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Recorrido con Tab, Shift+Tab, flechas, Enter y Espacio; filtros `administrador` + `inactiva` (D-016). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Dejar de usar el ratón. Abrir **Usuarios** y pulsar Tab desde el inicio de la página. | El foco avanza por los controles. |
| 3 | Verificación | Observar el foco en cada Tab. | El foco es visible en el filtro de rol, el filtro de estado, el botón de consulta y las opciones de orden. |
| 4 | Paso | Con las flechas, elegir rol `administrador` y estado `inactiva`. | Los filtros cambian. |
| 5 | Paso | Con Tab, llegar al botón de consulta y pulsar Enter. | Se envía la consulta. |
| 6 | Verificación | Revisar el resultado. | Aparece el aviso de listado vacío. |
| 7 | Paso | Con Tab y flechas, cambiar el campo y el sentido del orden. | Las opciones cambian. |
| 8 | Verificación | Pulsar Shift + Tab para volver atrás. | El foco retrocede y no queda atrapado en ningún control. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (video corto o capturas del foco en cada control.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

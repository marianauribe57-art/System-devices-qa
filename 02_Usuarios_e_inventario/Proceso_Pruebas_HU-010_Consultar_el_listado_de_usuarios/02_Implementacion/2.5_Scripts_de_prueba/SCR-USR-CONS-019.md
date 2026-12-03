# SCR-USR-CONS-019 · Mostrar la fecha de alta en español y en hora local

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-019.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-019 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la fecha de alta se presenta en español y en la hora local, manteniendo el mismo instante en dos zonas horarias. |
| Caso asociado | [USR-CONS-019](../2.4_Casos_de_prueba/USR-CONS-019.md) · RNF-007 / CC-013 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtros `administrador` + `activa`; cuenta Gloria Herrera con alta `2026-02-25T03:30:00Z` (D-019, ZH-1, ZH-2). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir las herramientas de desarrollador (F12) → menú ⋮ → **More tools → Sensors** y fijar la zona horaria (*Timezone override*) en `America/Bogota`. | El navegador usa la hora de Bogotá. |
| 2 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 3 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 4 | Paso | Seleccionar rol `administrador` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 5 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 6 | Verificación | Leer la fecha de alta de Gloria Herrera. | Se ve una fecha en español que corresponde al 24 feb 2026, 22:30 (Bogotá); el formato exacto se anota tal como aparece. |
| 7 | Paso | En **Sensors**, cambiar la zona horaria a `Europe/Madrid` y volver a pulsar el botón de consulta. Si la fecha no cambia, cerrar y abrir el navegador con esa zona y repetir la consulta. | El navegador usa la hora de Madrid. |
| 8 | Verificación | Leer de nuevo la fecha de alta de Gloria Herrera. | Se ve una fecha en español que corresponde al 25 feb 2026, 04:30 (Madrid); el formato exacto se anota tal como aparece. |
| 9 | Verificación | Comparar ambas con el valor del servicio `2026-02-25T03:30:00Z` (pestaña Red). | Las dos representan el mismo instante. |
| 10 | Paso | Quitar la zona horaria fijada en **Sensors**. | El navegador queda como al inicio. |

**Estado final esperado:** Se restablece la zona horaria America/Bogota.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura en cada zona horaria y valor original del servicio.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

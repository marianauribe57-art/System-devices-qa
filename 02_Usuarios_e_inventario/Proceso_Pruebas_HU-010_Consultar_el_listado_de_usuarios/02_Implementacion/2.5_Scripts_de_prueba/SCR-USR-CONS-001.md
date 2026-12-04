# SCR-USR-CONS-001 · Consultar usuarios filtrando por rol usuario y estado activa

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-001 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, al seleccionar un rol y un estado y pulsar el botón de consulta, solo se muestran las cuentas que cumplen ambas condiciones. |
| Caso asociado | [USR-CONS-001](../2.4_Casos_de_prueba/USR-CONS-001.md) · CA-HU-010-01 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtro rol: `usuario` · Filtro estado: `activa` (D-001). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Contar y leer las filas del listado. | Hay exactamente 3 filas: Andrea Bonilla, Bruno Cardona y Hernán Ibarra. |
| 6 | Verificación | Revisar el rol y el estado de cada fila. | Las 3 filas dicen rol usuario y estado activa; no aparece Camila Duarte ni cuentas de soporte o administrador. |
| 7 | Paso | Consultar, una por una, las combinaciones de rol y estado de las 8 cuentas de [2.3 Datos](../2.3_Datos_de_prueba.md). | Se muestra el resultado de cada combinación. |
| 8 | Verificación | Comparar las cuentas mostradas con la tabla de datos base de 2.3. | Aparecen las mismas 8 cuentas, con el mismo nombre, rol, estado y fecha de alta; ninguna se agregó, eliminó ni modificó (OBS-01 de la revisión por pares). |

**Estado final esperado:** Las 8 cuentas siguen igual; la consulta no modificó datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura del listado con los filtros visibles.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

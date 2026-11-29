# SCR-USR-CONS-013 · Recuperar la consulta anterior al regresar con Atrás

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-013 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que al usar Atrás se recupera la consulta de la dirección anterior y no la de la última visita. |
| Caso asociado | [USR-CONS-013](../2.4_Casos_de_prueba/USR-CONS-013.md) · CA-HU-010-06 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Consulta A: `usuario` + `activa` (D-013A). Consulta B: `soporte` + `inactiva` (D-013B). Acción: botón Atrás del navegador. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Revisar el listado. | Aparecen Andrea, Bruno y Hernán (consulta A). |
| 6 | Paso | Seleccionar rol `soporte` y estado `inactiva` y pulsar el botón de consulta. | Aparece solo Felipe Gómez (consulta B). |
| 7 | Paso | Pulsar el botón **Atrás** del navegador. | La página vuelve a la dirección anterior. |
| 8 | Verificación | Revisar los filtros. | Muestran rol `usuario` y estado `activa`. |
| 9 | Verificación | Revisar el listado. | Aparecen Andrea Bonilla, Bruno Cardona y Hernán Ibarra; no Felipe Gómez. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de la dirección y del listado después de Atrás.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

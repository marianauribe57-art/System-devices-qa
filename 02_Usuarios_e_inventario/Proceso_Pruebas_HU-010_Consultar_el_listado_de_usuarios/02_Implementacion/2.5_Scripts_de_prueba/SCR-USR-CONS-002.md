# SCR-USR-CONS-002 · Mantener los resultados al cambiar un filtro sin pulsar el botón de consulta

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-002 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que cambiar un filtro sin aplicar la consulta no genera una nueva solicitud ni cambia los resultados. |
| Caso asociado | [USR-CONS-002](../2.4_Casos_de_prueba/USR-CONS-002.md) · CA-HU-010-01 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Consulta inicial: `usuario` + `activa` (D-002A). Cambio sin aplicar: estado `inactiva` (D-002B). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Abrir las herramientas de desarrollador (F12) en la pestaña **Red** y limpiar el registro. | La pestaña Red queda vacía. |
| 4 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 5 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 6 | Verificación | Revisar el listado y la pestaña Red. | Se ven Andrea, Bruno y Hernán, y hay una solicitud de consulta de usuarios: es la que apareció al pulsar el botón en el paso 5. |
| 7 | Paso | Limpiar la pestaña Red y cambiar el estado a `inactiva` **sin** pulsar el botón de consulta. | El filtro de estado muestra `inactiva`. |
| 8 | Verificación | Esperar 5 s y revisar la pestaña Red. | No aparece ninguna solicitud nueva de consulta de usuarios. |
| 9 | Verificación | Revisar el listado. | Siguen Andrea Bonilla, Bruno Cardona y Hernán Ibarra; no aparece Camila Duarte. |

**Estado final esperado:** Sin cambios en los datos; el filtro de estado muestra `inactiva` pero no está aplicado.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura del listado tras el cambio y captura de la pestaña Red sin solicitud nueva.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

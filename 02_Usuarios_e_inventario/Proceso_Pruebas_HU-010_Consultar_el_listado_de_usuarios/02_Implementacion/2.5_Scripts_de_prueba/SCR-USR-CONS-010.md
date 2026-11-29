# SCR-USR-CONS-010 · Informar error de consulta cuando el servicio falla

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-010 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que un fallo del servicio se comunica como error y no se presenta como ausencia de usuarios. |
| Caso asociado | [USR-CONS-010](../2.4_Casos_de_prueba/USR-CONS-010.md) · CA-HU-010-05 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtros `usuario` + `activa`, con la solicitud al servicio de consulta bloqueada en el navegador (D-010). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Abrir las herramientas de desarrollador (F12) en la pestaña **Red**. | La pestaña Red está activa. |
| 4 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 5 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 6 | Verificación | Buscar en la pestaña Red la solicitud de consulta de usuarios que acaba de aparecer. | Se identifica la solicitud y el listado muestra Andrea, Bruno y Hernán. |
| 7 | Paso | Clic derecho sobre esa solicitud → **Block request URL**. | La dirección queda bloqueada. |
| 8 | Paso | Pulsar de nuevo el botón de consulta. | Se muestra el estado de carga y luego un aviso. |
| 9 | Verificación | Revisar la pestaña Red. | La solicitud de consulta aparece como bloqueada. |
| 10 | Verificación | Revisar el mensaje en pantalla. | Se muestra un aviso de error de consulta. |
| 11 | Verificación | Buscar el aviso de listado vacío. | No aparece; tampoco una tabla sin filas presentada como resultado correcto. |
| 12 | Paso | Desactivar el bloqueo de solicitudes. | El navegador vuelve a su estado normal. |

**Estado final esperado:** Sin cambios en los datos; se quita el bloqueo al terminar.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura del aviso de error y de la solicitud bloqueada en la pestaña Red.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

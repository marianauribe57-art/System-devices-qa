# SCR-USR-CONS-004 · Ordenar el listado por fecha de alta en sentido ascendente y descendente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-004 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que el listado se ordena por fecha de alta en ambos sentidos sin modificar los datos de las cuentas. |
| Caso asociado | [USR-CONS-004](../2.4_Casos_de_prueba/USR-CONS-004.md) · CA-HU-010-02 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Orden: `fecha de alta` ascendente (D-004A) y luego descendente (D-004B). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Paso | Elegir orden por `fecha de alta`, sentido `ascendente`. | El listado se reordena. |
| 6 | Verificación | Leer el orden y la fecha de alta de las filas. | Bruno Cardona (15 ene 2026) → Hernán Ibarra (2 mar 2026) → Andrea Bonilla (12 jun 2026). |
| 7 | Paso | Cambiar el sentido a `descendente`. | El listado se reordena. |
| 8 | Verificación | Leer el orden de las filas. | Andrea Bonilla → Hernán Ibarra → Bruno Cardona. |
| 9 | Verificación | Comparar los datos de cada fila con [2.3](../2.3_Datos_de_prueba.md). | Ningún dato cambió. |

**Estado final esperado:** Los datos de las 3 cuentas son iguales a los de [2.3](../2.3_Datos_de_prueba.md).

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de cada orden.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

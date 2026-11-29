# SCR-USR-CONS-003 · Ordenar el listado por nombre en sentido ascendente y descendente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-003 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que el listado se ordena por nombre en ambos sentidos sin modificar los datos de las cuentas. |
| Caso asociado | [USR-CONS-003](../2.4_Casos_de_prueba/USR-CONS-003.md) · CA-HU-010-02 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Orden: `nombre` ascendente (D-003A) y luego `nombre` descendente (D-003B). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con `daniel.estrada@devsys.test` y la contraseña de prueba `Consulta2026`. | La sesión queda iniciada como Daniel Estrada (soporte). |
| 2 | Paso | Abrir la pantalla **Usuarios**. | Se muestran los filtros de rol y estado, las opciones de orden y el botón de consulta. |
| 3 | Paso | Seleccionar rol `usuario` y estado `activa`. | Los filtros muestran los valores seleccionados. |
| 4 | Paso | Pulsar el botón de consulta. | Se muestra el estado de carga y luego el resultado. |
| 5 | Verificación | Anotar los datos de cada fila (nombre, correo, rol, estado, fecha de alta). | Coinciden con U-01, U-02 y U-08 de 2.3. |
| 6 | Paso | Elegir orden por `nombre`, sentido `ascendente`. | El listado se reordena. |
| 7 | Verificación | Leer el orden de las filas. | Andrea Bonilla → Bruno Cardona → Hernán Ibarra. |
| 8 | Paso | Cambiar el sentido a `descendente`. | El listado se reordena. |
| 9 | Verificación | Leer el orden de las filas. | Hernán Ibarra → Bruno Cardona → Andrea Bonilla. |
| 10 | Verificación | Comparar los datos de cada fila con los anotados. | Ningún dato cambió. |

**Estado final esperado:** Los datos de las 3 cuentas son iguales a los de [2.3](../2.3_Datos_de_prueba.md).

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (captura de cada orden.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

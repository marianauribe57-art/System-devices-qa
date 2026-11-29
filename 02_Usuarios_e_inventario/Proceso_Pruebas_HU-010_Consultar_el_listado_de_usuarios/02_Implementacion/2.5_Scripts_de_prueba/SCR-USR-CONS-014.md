# SCR-USR-CONS-014 · Rechazar la consulta número 31 dentro del mismo minuto

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-CONS-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CONS-014 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que se aceptan hasta 30 consultas de usuarios por minuto y que la adicional se rechaza, se informa y no modifica registros. |
| Caso asociado | [USR-CONS-014](../2.4_Casos_de_prueba/USR-CONS-014.md) · CA-HU-010-07 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Filtros `usuario` + `activa`; 31 consultas seguidas dentro del mismo minuto (D-014, LIM-30 y LIM-31). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Esperar 61 s sin hacer consultas de usuarios. | El contador del minuto queda libre. |
| 2 | Verificación | Con la sesión de U-04, consultar cada combinación de rol y estado y contar las cuentas. | Hay 8 cuentas con los mismos datos de [2.3](../2.3_Datos_de_prueba.md). |
| 3 | Paso | Esperar otros 61 s. | El contador del minuto queda libre. |
| 4 | Paso | En Postman, preparar la solicitud de consulta de usuarios con filtros `usuario` + `activa`; para la sesión de U-04, copiar de la pestaña **Red** la credencial de sesión que el navegador envía en la solicitud de consulta de usuarios y añadirla en Postman (no se especifica su nombre: la ficha no lo dice). Configurar el **Runner** con 31 iteraciones seguidas. | Runner listo. |
| 5 | Paso | Iniciar el Runner entre los segundos :00 y :05 de un minuto del reloj y anotar la hora de la primera y de la última respuesta. | Se envían las 31 solicitudes. |
| 6 | Verificación | Comparar la hora de la primera y la última respuesta. | Las 31 quedaron dentro del mismo minuto; si no, esperar 61 s y repetir desde el paso 4. |
| 7 | Verificación | Revisar las respuestas 1 a 30. | Ninguna se rechaza por exceso de frecuencia; todas devuelven el listado. |
| 8 | Verificación | Revisar la respuesta 31. | Se rechaza por exceso de solicitudes; se anotan el código y el mensaje tal como aparecen. |
| 9 | Verificación | Revisar el cuerpo de la respuesta 31. | No trae resultados nuevos del listado. |
| 10 | Paso | Esperar 61 s y repetir la verificación del paso 2. | — |
| 11 | Verificación | Comparar con el paso 2. | Siguen las 8 cuentas sin cambios. |

**Estado final esperado:** Las 8 cuentas siguen igual. Antes de otro caso se espera 61 s.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (registro de las 31 solicitudes con su hora y respuesta (Postman Runner o pestaña Red); captura del aviso de la 31.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

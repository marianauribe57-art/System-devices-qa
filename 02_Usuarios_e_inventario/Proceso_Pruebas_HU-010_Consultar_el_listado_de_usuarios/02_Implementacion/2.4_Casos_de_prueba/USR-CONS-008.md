# USR-CONS-008 · Rechazar la solicitud directa al servicio de consulta sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-008.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-008 |
| Nombre | Rechazar la solicitud directa al servicio de consulta sin sesión |
| Descripción | Verificar que el servicio comprueba la sesión aunque se le llame directamente, sin pasar por el menú, y que el rechazo no modifica registros. |
| Número de orden de ejecución | 2 de 20 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-04** · RNF-002 / CC-003 |
| Escenario | ESC-USR-CONS-008 · Solicitud directa al servicio sin sesión · Excepción (error path) |
| Tipo de prueba y técnica | No funcional (seguridad) · Caja negra · Partición de equivalencia (sesión) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Postman disponible, sin credenciales de sesión de Device Systems para la solicitud del caso.<br>3. Se conoce la dirección del servicio de consulta de usuarios (registrada en [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | Solicitud desde Postman al servicio de consulta de usuarios, **sin** credenciales de sesión, con rol `usuario` y estado `activa` (D-008). |
| Resultado esperado | El servicio rechaza la solicitud: la respuesta no contiene datos de ninguna cuenta, es distinta de la respuesta de un listado vacío y su mensaje se refiere a la sesión o al acceso. Se registran el código y el mensaje tal como se observen (la ficha no los especifica). |
| Postcondición | Las 8 cuentas siguen igual (verificado con una consulta autenticada antes y después). |
| Evidencia requerida | Captura de la solicitud y la respuesta en Postman; captura de la consulta antes y después. |
| Preguntas al PO relacionadas | Ninguna |

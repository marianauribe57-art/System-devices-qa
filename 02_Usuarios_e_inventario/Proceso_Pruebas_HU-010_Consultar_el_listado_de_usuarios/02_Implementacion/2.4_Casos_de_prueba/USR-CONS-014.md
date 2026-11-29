# USR-CONS-014 · Rechazar la consulta número 31 dentro del mismo minuto

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-014.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-014 |
| Nombre | Rechazar la consulta número 31 dentro del mismo minuto |
| Descripción | Verificar que se aceptan hasta 30 consultas de usuarios por minuto y que la adicional se rechaza, se informa y no modifica registros. |
| Número de orden de ejecución | 19 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-07** · RNF-006 / CC-011–012 |
| Escenario | ESC-USR-CONS-014 · Exceso de consultas en el mismo minuto · Excepción (error path) |
| Tipo de prueba y técnica | Funcional y no funcional · Caja negra · Valores límite (30 / 31) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Han pasado al menos 61 s desde la última consulta de usuarios.<br>4. Se conoce la dirección del servicio de consulta (para el conteo con Postman Runner). |
| Datos de entrada | Filtros `usuario` + `activa`; 31 consultas seguidas dentro del mismo minuto (D-014, LIM-30 y LIM-31). |
| Resultado esperado | Las consultas 1 a 30 devuelven el listado sin rechazo por frecuencia. La consulta 31 se rechaza y se informa el exceso; no muestra resultados nuevos. Se registran el código y el mensaje tal como se observen. |
| Postcondición | Las 8 cuentas siguen igual. Antes de otro caso se espera 61 s. |
| Evidencia requerida | Registro de las 31 solicitudes con su hora y respuesta (Postman Runner o pestaña Red); captura del aviso de la 31. |
| Preguntas al PO relacionadas | PA-06, PA-07 |

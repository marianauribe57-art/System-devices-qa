# USR-ELI-004 · Rechazar la eliminación de un usuario con un solo préstamo devuelto

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-004.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-004 |
| Nombre | Rechazar la eliminación de un usuario con un solo préstamo devuelto |
| Descripción | Verificar el valor límite: con un único préstamo, aunque esté devuelto, la cuenta no se elimina y se conserva su historial. |
| Número de orden de ejecución | 6 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **CA-HU-013-03** · RNF-003 / CC-006 |
| Escenario | ESC-USR-ELI-004 · Usuario con un solo préstamo devuelto · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Valor límite (1 préstamo) · Tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial. |
| Datos de entrada | U-07 Gloria Herrera, con el préstamo devuelto P-03 del equipo EQ-03 (D-004). |
| Resultado esperado | El servicio impide la eliminación. Gloria Herrera sigue en el listado y su historial conserva P-03 devuelto. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Respuesta del rechazo; capturas del historial antes y después. |
| Preguntas al PO relacionadas | PA-01, PA-02, PA-04 |

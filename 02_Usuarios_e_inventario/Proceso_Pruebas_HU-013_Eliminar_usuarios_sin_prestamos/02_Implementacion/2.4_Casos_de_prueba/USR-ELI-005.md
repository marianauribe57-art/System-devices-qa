# USR-ELI-005 · Rechazar la eliminación de un usuario que devolvió todos sus préstamos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-005.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-005 |
| Nombre | Rechazar la eliminación de un usuario que devolvió todos sus préstamos |
| Descripción | Verificar la regla 20 y la regla 21: haber devuelto todos los equipos no habilita la eliminación y no se borran préstamos para permitirla. |
| Número de orden de ejecución | 7 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **CA-HU-013-03** · RNF-003 / CC-006 |
| Escenario | ESC-USR-ELI-005 · Usuario que devolvió todos sus préstamos · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados · Tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial. |
| Datos de entrada | U-08 Hernán Ibarra, con los préstamos devueltos P-04, P-05 y P-06 (D-005). |
| Resultado esperado | El servicio impide la eliminación. Hernán Ibarra sigue en el listado y su historial conserva **los tres** préstamos devueltos; ninguno desaparece. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Respuesta del rechazo; capturas del historial antes y después con los 3 préstamos. |
| Preguntas al PO relacionadas | PA-01, PA-02, PA-04 |

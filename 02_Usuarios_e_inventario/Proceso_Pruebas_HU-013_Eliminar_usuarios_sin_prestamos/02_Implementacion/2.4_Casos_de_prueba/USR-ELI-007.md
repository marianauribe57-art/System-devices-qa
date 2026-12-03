# USR-ELI-007 · Informar que el usuario no existe al eliminar con un identificador sin cuenta

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-007.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-007 |
| Nombre | Informar que el usuario no existe al eliminar con un identificador sin cuenta |
| Descripción | Verificar que, si el identificador no corresponde a ninguna cuenta, se informa la situación y no se modifica ningún usuario ni préstamo. |
| Número de orden de ejecución | 3 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **CA-HU-013-04** · RNF-003 / CC-006 |
| Escenario | ESC-USR-ELI-007 · Identificador que no corresponde a ninguna cuenta · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia · Tabla de decisión (R5) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial. |
| Datos de entrada | ID-INEXISTENTE: identificador con el mismo formato que los de 2.3, que no está asignado a ninguna cuenta (D-007). |
| Resultado esperado | El servicio informa que no existe una cuenta con ese identificador. Los 9 usuarios siguen en el listado y sus préstamos no cambian. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Respuesta del servicio; capturas del listado antes y después. |
| Preguntas al PO relacionadas | PA-01, PA-03, PA-04 |

# USR-ELI-012 · Identificar en el registro de operaciones una eliminación aceptada

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-012.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-012 |
| Nombre | Identificar en el registro de operaciones una eliminación aceptada |
| Descripción | Verificar que la respuesta de una eliminación aceptada permite identificar la operación y relacionarla con su registro de acción, resultado y duración (RNF-008 / CC-014). |
| Número de orden de ejecución | 12 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **RNF-008 / CC-014** |
| Escenario | ESC-USR-ELI-012 · Seguimiento de una eliminación aceptada · Calidad |
| Tipo de prueba y técnica | No funcional (seguimiento) · Caja negra · Inspección de la respuesta y del registro |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Acceso de lectura al registro de operaciones del servicio (PA-09). |
| Datos de entrada | U-04 Daniel Estrada, sin préstamos (D-012). |
| Resultado esperado | La respuesta trae un identificador de la operación. En el registro de operaciones existe una entrada con ese identificador que indica la acción (eliminación), el resultado (aceptada) y la duración. |
| Postcondición | U-04 eliminado. |
| Evidencia requerida | Respuesta con el identificador; captura de la entrada del registro. |
| Preguntas al PO relacionadas | PA-01, PA-04, PA-09 |

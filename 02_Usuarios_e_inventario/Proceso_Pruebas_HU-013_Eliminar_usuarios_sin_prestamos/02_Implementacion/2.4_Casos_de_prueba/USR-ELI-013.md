# USR-ELI-013 · Relacionar el aviso de un rechazo con su registro de operaciones

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-013.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-013 |
| Nombre | Relacionar el aviso de un rechazo con su registro de operaciones |
| Descripción | Verificar que la respuesta de una eliminación rechazada permite identificarla y relacionar el aviso con su registro (RNF-008 / CC-014–015). |
| Número de orden de ejecución | 9 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **RNF-008 / CC-014–015** |
| Escenario | ESC-USR-ELI-013 · Seguimiento de una eliminación rechazada · Calidad |
| Tipo de prueba y técnica | No funcional (seguimiento) · Caja negra · Inspección de la respuesta y del registro |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Acceso de lectura al registro de operaciones del servicio (PA-09). |
| Datos de entrada | U-05 Elena Fuentes, con P-01 activo (D-013). |
| Resultado esperado | La respuesta del rechazo trae un identificador de la operación. El registro tiene una entrada con ese identificador, con la acción, el resultado (rechazada) y la duración. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Respuesta del rechazo con el identificador; captura de la entrada del registro. |
| Preguntas al PO relacionadas | PA-01, PA-02, PA-04, PA-09 |

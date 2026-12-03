# USR-ELI-009 · Informar la situación al eliminar con un identificador vacío o no válido

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-009.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-009 |
| Nombre | Informar la situación al eliminar con un identificador vacío o no válido |
| Descripción | Verificar que una solicitud sin identificador o con un formato no válido se informa y no elimina a ningún usuario. |
| Número de orden de ejecución | 2 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **CA-HU-013-04** |
| Escenario | ESC-USR-ELI-009 · Solicitud con identificador vacío o no válido · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clase no válida) |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial. |
| Datos de entrada | ID-VACIO (D-009A) e ID-MAL-FORMADO (D-009B). |
| Resultado esperado | En las dos solicitudes el servicio informa la situación y no elimina ninguna cuenta: siguen los 9 usuarios. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Las dos respuestas del servicio; captura del listado al final. |
| Preguntas al PO relacionadas | PA-01, PA-04, PA-05 |

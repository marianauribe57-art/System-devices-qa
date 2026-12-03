# USR-ELI-008 · Informar que la cuenta no existe al eliminar dos veces el mismo usuario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-008.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-008 |
| Nombre | Informar que la cuenta no existe al eliminar dos veces el mismo usuario |
| Descripción | Verificar que una segunda solicitud sobre una cuenta ya eliminada se informa como usuario inexistente y no afecta a otros usuarios. |
| Número de orden de ejecución | 11 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **CA-HU-013-04** |
| Escenario | ESC-USR-ELI-008 · Segunda eliminación de una cuenta ya eliminada · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial. |
| Datos de entrada | U-02 Bruno Cardona, sin préstamos (D-008). |
| Resultado esperado | La primera solicitud elimina a Bruno Cardona. La segunda informa que la cuenta no existe, y los demás usuarios no cambian. |
| Postcondición | U-02 eliminado. Los demás usuarios y los 9 préstamos sin cambios. |
| Evidencia requerida | Las dos respuestas del servicio; captura del listado al final. |
| Preguntas al PO relacionadas | PA-01, PA-03, PA-04, PA-06 |

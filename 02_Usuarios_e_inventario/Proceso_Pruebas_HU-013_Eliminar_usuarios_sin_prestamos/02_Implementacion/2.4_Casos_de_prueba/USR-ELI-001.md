# USR-ELI-001 · Eliminar un usuario sin préstamos asociados

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-001.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-001 |
| Nombre | Eliminar un usuario sin préstamos asociados |
| Descripción | Verificar que el servicio elimina una cuenta sin ningún préstamo y que deja de aparecer en el listado, sin afectar a los demás usuarios. |
| Número de orden de ejecución | 10 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **CA-HU-013-01** |
| Escenario | ESC-USR-ELI-001 · Eliminación de un usuario sin préstamos · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia · Valor límite (0 préstamos) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial. |
| Datos de entrada | U-01 Andrea Bonilla, sin préstamos (D-001). |
| Resultado esperado | El servicio confirma la eliminación. Andrea Bonilla ya no aparece en el listado de usuarios `usuario` + `activa`; siguen Bruno Cardona, Camila Duarte, Elena Fuentes, Hernán Ibarra e Iván Jaramillo, y los 9 préstamos no cambian. |
| Postcondición | U-01 eliminada. Quedan 8 usuarios y los 9 préstamos. |
| Evidencia requerida | Respuesta del servicio en Postman y capturas del listado antes y después. |
| Preguntas al PO relacionadas | PA-01, PA-04, PA-06 |

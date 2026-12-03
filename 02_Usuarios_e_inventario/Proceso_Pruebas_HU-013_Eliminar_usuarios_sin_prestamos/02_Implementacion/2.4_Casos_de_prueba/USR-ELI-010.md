# USR-ELI-010 · Conservar la eliminación después de reiniciar el servicio

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-010.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-010 |
| Nombre | Conservar la eliminación después de reiniciar el servicio |
| Descripción | Verificar que una eliminación aceptada se mantiene en las consultas después del reinicio del servicio (RNF-003 / CC-004). |
| Número de orden de ejecución | 14 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **RNF-003 / CC-004** |
| Escenario | ESC-USR-ELI-010 · Eliminación conservada tras reiniciar el servicio · Calidad |
| Tipo de prueba y técnica | No funcional (conservación de datos) · Caja negra · Transición de estados |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01).<br>4. Sesión web de consulta abierta con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / contraseña de prueba `Clave2026g`), solo para revisar listados e historial.<br>5. Ventana de reinicio acordada con el responsable del ambiente (PA-08). |
| Datos de entrada | U-03 Camila Duarte, sin préstamos (D-010). |
| Resultado esperado | Después del reinicio, Camila Duarte sigue sin aparecer en el listado. |
| Postcondición | U-03 eliminada. |
| Evidencia requerida | Respuesta de la eliminación; constancia del reinicio (hora); captura del listado después del reinicio. |
| Preguntas al PO relacionadas | PA-01, PA-04, PA-06, PA-08 |

# USR-CRE-003 · Rechazar identificador duplicado

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-USR-CRE-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CRE-003 |
| Nombre | Rechazar identificador duplicado |
| Descripción | Verificar: rechazar identificador duplicado. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-011 · HU-011 · Criterio propuesto: CA-HU-011-03 |
| Escenario | ESC-USR-CRE-003 · Rechazar identificador duplicado · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia |
| Prioridad | Alta (provisional) |
| Precondición | Existe previamente un usuario con email ficticio `qa.hu011.dup@example.test`; se envía otra solicitud con ese mismo identificador. |
| Datos de entrada | Fila D-003 de [2.3 Datos](../2.3_Datos_de_prueba.md). Usar solo valores ficticios y adaptar al contrato oficial. |
| Resultado esperado | El servicio rechaza el duplicado y no crea un segundo usuario. Respuesta exacta pendiente de PA-03/04. |
| Postcondición | Permanece un único registro para el identificador. |
| Evidencia requerida | Solicitud y respuesta del cliente API, más consulta/registro que demuestre el estado persistido; no generar evidencia hasta ejecutar. |

**Pendiente:** confirmar campos, endpoint, autenticación, códigos HTTP y esquema de respuesta con PA-01 a PA-05.

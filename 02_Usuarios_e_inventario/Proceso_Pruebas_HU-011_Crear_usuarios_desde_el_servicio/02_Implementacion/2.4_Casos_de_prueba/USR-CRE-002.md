# USR-CRE-002 · Rechazar creación sin campo obligatorio

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-USR-CRE-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CRE-002 |
| Nombre | Rechazar creación sin campo obligatorio |
| Descripción | Verificar: rechazar creación sin campo obligatorio. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-011 · HU-011 · Criterio propuesto: CA-HU-011-02 |
| Escenario | ESC-USR-CRE-002 · Rechazar creación sin campo obligatorio · Alterno / excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia |
| Prioridad | Alta (provisional) |
| Precondición | Una solicitud igual a la válida, pero omite únicamente el campo obligatorio confirmado por PO. En el ejemplo se omite email. |
| Datos de entrada | Fila D-002 de [2.3 Datos](../2.3_Datos_de_prueba.md). Usar solo valores ficticios y adaptar al contrato oficial. |
| Resultado esperado | El servicio rechaza la solicitud, informa el campo inválido según contrato y no crea registro. Código y esquema pendientes de PA-02/04. |
| Postcondición | No existe un usuario nuevo asociado a la solicitud. |
| Evidencia requerida | Solicitud y respuesta del cliente API, más consulta/registro que demuestre el estado persistido; no generar evidencia hasta ejecutar. |

**Pendiente:** confirmar campos, endpoint, autenticación, códigos HTTP y esquema de respuesta con PA-01 a PA-05.

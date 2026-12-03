# USR-CRE-001 · Crear usuario con datos válidos

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-USR-CRE-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CRE-001 |
| Nombre | Crear usuario con datos válidos |
| Descripción | Verificar: crear usuario con datos válidos. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-011 · HU-011 · Criterio propuesto: CA-HU-011-01 |
| Escenario | ESC-USR-CRE-001 · Crear usuario con datos válidos · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia |
| Prioridad | Alta (provisional) |
| Precondición | Una solicitud con datos ficticios válidos según el contrato oficial. El campo email es ilustrativo y debe sustituirse si el contrato usa otro identificador. |
| Datos de entrada | Fila D-001 de [2.3 Datos](../2.3_Datos_de_prueba.md). Usar solo valores ficticios y adaptar al contrato oficial. |
| Resultado esperado | El servicio responde según el contrato de éxito y persiste exactamente un usuario con los datos permitidos. Código y cuerpo exactos pendientes de PA-04. |
| Postcondición | El usuario de prueba existe una sola vez. |
| Evidencia requerida | Solicitud y respuesta del cliente API, más consulta/registro que demuestre el estado persistido; no generar evidencia hasta ejecutar. |

**Pendiente:** confirmar campos, endpoint, autenticación, códigos HTTP y esquema de respuesta con PA-01 a PA-05.

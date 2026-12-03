# SCR-USR-CRE-002 · Rechazar creación sin campo obligatorio

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/USR-CRE-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CRE-002 |
| Descripción | Pasos y verificaciones para rechazar creación sin campo obligatorio. |
| Caso asociado | USR-CRE-002 · criterio propuesto CA-HU-011-02 |
| Antes de empezar | Confirmar endpoint, contrato, permisos, ambiente, datos ficticios y precondiciones del caso. |

> Un paso = una acción. No registrar resultados reales hasta ejecutar.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Preparar una solicitud válida de referencia. | Payload de referencia conforme al contrato. |
| 2 | Paso | Eliminar únicamente el campo obligatorio definido para el caso. | La única variación es la ausencia de ese campo. |
| 3 | Paso | Enviar la solicitud al servicio. | El servicio recibe la solicitud. |
| 4 | Paso | Consultar el almacenamiento usando un identificador de correlación o búsqueda autorizada. | La consulta no altera los datos. |
| 5 | Verificación | Revisar la respuesta de validación. | El servicio rechaza la solicitud e identifica el campo, conforme al contrato. |
| 6 | Verificación | Comprobar que no se creó el usuario. | No existe un registro nuevo derivado de la solicitud. |

**Al terminar:** registrar Pasó / Falló / Bloqueado solo después de una corrida real en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

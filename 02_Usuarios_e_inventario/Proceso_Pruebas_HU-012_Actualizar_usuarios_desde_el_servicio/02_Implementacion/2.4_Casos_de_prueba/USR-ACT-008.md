# USR-ACT-008 · Rechazar nombre fuera de 3 a 50 caracteres

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-008.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-008 |
| Nombre | Rechazar nombre fuera de 3 a 50 caracteres |
| Descripción | Verificar que el servicio rechaza un nombre de 2 caracteres y uno de 51, e informa la validación incumplida. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-06 |
| Escenario | ESC-USR-ACT-008 · Rechazar nombre fuera de 3 a 50 caracteres · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Análisis de valores límite |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-008 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-008A (nombre de 2 caracteres) y D-008B (nombre de 51 caracteres, E-04) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El servicio rechaza la solicitud, informa la validación incumplida y conserva el registro previo. |
| Postcondición | La cuenta BA-008 conserva su registro previo. |
| Evidencia requerida | Solicitudes y respuestas; consulta de la cuenta antes y después. |

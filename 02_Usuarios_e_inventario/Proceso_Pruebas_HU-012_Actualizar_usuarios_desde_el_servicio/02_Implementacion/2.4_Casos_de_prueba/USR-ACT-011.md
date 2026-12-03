# USR-ACT-011 · Rechazar contraseña con longitud no admitida

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-011.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-011 |
| Nombre | Rechazar contraseña con longitud no admitida |
| Descripción | Verificar que el servicio rechaza una contraseña de 7 caracteres y una de 73. |
| Número de orden de ejecución | 11 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-06 |
| Escenario | ESC-USR-ACT-011 · Rechazar contraseña con longitud no admitida · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Análisis de valores límite |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-011 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-011A (contraseña de 7 caracteres) y D-011B (contraseña de 73 caracteres, E-03) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El servicio rechaza la solicitud, informa la validación incumplida y conserva el registro previo. |
| Postcondición | La cuenta BA-011 conserva su registro previo. |
| Evidencia requerida | Solicitudes y respuestas; consulta de la cuenta antes y después. |

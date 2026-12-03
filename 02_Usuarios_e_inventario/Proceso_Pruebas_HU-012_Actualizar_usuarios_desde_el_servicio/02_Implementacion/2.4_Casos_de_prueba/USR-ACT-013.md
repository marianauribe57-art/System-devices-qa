# USR-ACT-013 · Rechazar contraseña con espacios o con el nombre

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-013.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-013 |
| Nombre | Rechazar contraseña con espacios o con el nombre |
| Descripción | Verificar que el servicio rechaza una contraseña con espacios y una que contiene el nombre de la persona. |
| Número de orden de ejecución | 13 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-06 |
| Escenario | ESC-USR-ACT-013 · Rechazar contraseña con espacios o con el nombre · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clases inválidas) |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-013 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-013A (contraseña con espacios) y D-013B (contraseña que contiene el nombre «Valeria») (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El servicio rechaza la solicitud, informa la validación incumplida y conserva el registro previo. |
| Postcondición | La cuenta BA-013 conserva su registro previo. |
| Evidencia requerida | Solicitudes y respuestas; consulta de la cuenta antes y después. |

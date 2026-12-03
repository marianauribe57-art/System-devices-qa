# USR-ACT-009 · Rechazar correo no válido

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-009.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-009 |
| Nombre | Rechazar correo no válido |
| Descripción | Verificar que el servicio rechaza un correo sin @ y uno sin dominio. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-06 |
| Escenario | ESC-USR-ACT-009 · Rechazar correo no válido · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clases inválidas) |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-009 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-009A (correo sin @) y D-009B (correo sin dominio) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El servicio rechaza la solicitud, informa la validación incumplida y conserva el registro previo. |
| Postcondición | La cuenta BA-009 conserva su registro previo. |
| Evidencia requerida | Solicitudes y respuestas; consulta de la cuenta antes y después. |

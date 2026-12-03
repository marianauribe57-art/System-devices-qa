# USR-ACT-012 · Rechazar contraseña sin mayúscula, minúscula o número

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-012.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-012 |
| Nombre | Rechazar contraseña sin mayúscula, minúscula o número |
| Descripción | Verificar que el servicio rechaza una contraseña a la que le falta mayúscula, minúscula o número. |
| Número de orden de ejecución | 12 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-06 |
| Escenario | ESC-USR-ACT-012 · Rechazar contraseña sin mayúscula, minúscula o número · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clases inválidas) |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-012 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-012A (sin mayúscula), D-012B (sin minúscula) y D-012C (sin número) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El servicio rechaza la solicitud, informa la validación incumplida y conserva el registro previo. |
| Postcondición | La cuenta BA-012 conserva su registro previo. |
| Evidencia requerida | Solicitudes y respuestas; consulta de la cuenta antes y después. |

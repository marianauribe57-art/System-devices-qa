# USR-ACT-001 · Actualizar completamente un usuario con datos válidos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-001 |
| Nombre | Actualizar completamente un usuario con datos válidos |
| Descripción | Verificar que el servicio guarda los datos de reemplazo de un usuario existente y que una consulta posterior refleja la información actualizada. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-01 |
| Escenario | ESC-USR-ACT-001 · Actualizar completamente un usuario · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clases válidas) |
| Prioridad | Alta |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-001 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-001 (actualización completa de BA-001) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El sistema guarda los datos aceptados y una consulta posterior muestra la información de D-001 sin revelar la contraseña. |
| Postcondición | La cuenta BA-001 tiene los datos de D-001. |
| Evidencia requerida | Solicitud y respuesta; consulta de la cuenta antes y después. |

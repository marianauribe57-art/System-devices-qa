# USR-ACT-014 · Verificar que la contraseña no se revela al actualizar

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-014.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-014 |
| Nombre | Verificar que la contraseña no se revela al actualizar |
| Descripción | Verificar que ninguna respuesta de actualización ni consulta posterior revela la contraseña en texto legible. |
| Número de orden de ejecución | 14 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: RNF-001 / CC-001 |
| Escenario | ESC-USR-ACT-014 · Confidencialidad de la contraseña · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de confidencialidad (RNF-001) |
| Prioridad | Alta |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-014 con los datos base de 2.3 y se conoce su identificador (PA-03).<br>3. Se acordó cómo revisar la información almacenada (PA-09). |
| Datos de entrada | D-014 (actualización parcial de la contraseña de BA-014) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | La contraseña no aparece en texto legible en la respuesta de la actualización, en las consultas posteriores ni en la información almacenada. |
| Postcondición | La cuenta BA-014 tiene la contraseña de D-014. |
| Evidencia requerida | Respuesta de la actualización; resultado de las consultas; constancia de la revisión del almacenamiento. |

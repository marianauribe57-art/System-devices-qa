# USR-ACT-016 · Verificar que la respuesta permite identificar la atención

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-016.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-016 |
| Nombre | Verificar que la respuesta permite identificar la atención |
| Descripción | Verificar que la respuesta de la actualización se puede relacionar con su registro de atención mediante un identificador, con acción, resultado y duración. |
| Número de orden de ejecución | 15 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: RNF-008 / CC-014 |
| Escenario | ESC-USR-ACT-016 · Identificación de la atención · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de trazabilidad (RNF-008) |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-016 con los datos base de 2.3 y se conoce su identificador (PA-03).<br>3. Se conoce dónde consultar el registro de acción, resultado y duración (PA-10). |
| Datos de entrada | D-016 (actualización parcial del nombre de BA-016) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | La respuesta incluye un identificador que permite relacionarla con el registro de atención, con acción, resultado y duración. |
| Postcondición | La cuenta BA-016 tiene el nombre de D-016. |
| Evidencia requerida | Respuesta de la actualización; extracto del registro de la atención. |

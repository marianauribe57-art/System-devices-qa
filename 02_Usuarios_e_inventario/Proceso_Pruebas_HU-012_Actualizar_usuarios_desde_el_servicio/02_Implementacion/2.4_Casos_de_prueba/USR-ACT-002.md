# USR-ACT-002 · Actualizar parcialmente un usuario conservando los datos no enviados

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-002 |
| Nombre | Actualizar parcialmente un usuario conservando los datos no enviados |
| Descripción | Verificar que una actualización parcial guarda solo los datos enviados y conserva los demás. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-02 |
| Escenario | ESC-USR-ACT-002 · Actualizar parcialmente un usuario · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clases válidas) |
| Prioridad | Alta |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe las cuentas BA-002A, BA-002B y BA-002C con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-002A (solo el nombre), D-002B (correo y rol) y D-002C (solo la contraseña) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se guardan los cambios enviados y se conservan los datos no incluidos; ninguna respuesta ni consulta muestra la contraseña. |
| Postcondición | Las tres cuentas tienen los cambios enviados y conservan lo demás. |
| Evidencia requerida | Solicitudes y respuestas; consultas de las cuentas antes y después. |

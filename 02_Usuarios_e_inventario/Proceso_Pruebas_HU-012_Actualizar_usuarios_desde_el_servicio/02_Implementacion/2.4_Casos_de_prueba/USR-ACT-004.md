# USR-ACT-004 · Actualizar la contraseña con 8 y con 72 caracteres

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-004 |
| Nombre | Actualizar la contraseña con 8 y con 72 caracteres |
| Descripción | Verificar que una actualización parcial acepta los valores límite de longitud de la contraseña. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-02 |
| Escenario | ESC-USR-ACT-004 · Actualizar la contraseña en los límites · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Análisis de valores límite |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-004 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-004A (contraseña de 8 caracteres) y D-004B (contraseña de 72 caracteres, E-02) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se acepta cada contraseña, se conservan nombre, correo y rol, y ninguna respuesta ni consulta muestra la contraseña. |
| Postcondición | La cuenta BA-004 tiene la contraseña de D-004B. |
| Evidencia requerida | Solicitudes y respuestas; consultas de la cuenta. |

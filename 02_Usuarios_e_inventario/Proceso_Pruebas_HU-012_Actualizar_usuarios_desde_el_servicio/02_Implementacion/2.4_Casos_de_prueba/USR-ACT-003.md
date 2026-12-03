# USR-ACT-003 · Actualizar el nombre con 3 y con 50 caracteres

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-003 |
| Nombre | Actualizar el nombre con 3 y con 50 caracteres |
| Descripción | Verificar que una actualización parcial acepta los valores límite de longitud del nombre. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-02 |
| Escenario | ESC-USR-ACT-003 · Actualizar el nombre en los límites · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Análisis de valores límite |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe la cuenta BA-003 con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-003A (nombre de 3 caracteres) y D-003B (nombre de 50 caracteres, E-01) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se guarda cada nombre y se conservan el correo y el rol. |
| Postcondición | La cuenta BA-003 tiene el nombre de D-003B. |
| Evidencia requerida | Solicitudes y respuestas; consultas de la cuenta. |

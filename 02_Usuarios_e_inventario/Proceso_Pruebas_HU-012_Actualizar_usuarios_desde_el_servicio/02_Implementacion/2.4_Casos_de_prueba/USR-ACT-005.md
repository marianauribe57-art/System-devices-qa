# USR-ACT-005 · Rechazar el correo de otra cuenta

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-005 |
| Nombre | Rechazar el correo de otra cuenta |
| Descripción | Verificar que el servicio rechaza asignar a un usuario el correo que ya usa otra cuenta, informa la duplicidad y conserva ambas cuentas sin cambios. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-03 |
| Escenario | ESC-USR-ACT-005 · Rechazar el correo de otra cuenta · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia, tabla de decisión y transición de estados |
| Prioridad | Alta |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe las cuentas BA-005A y BA-005B con los datos base de 2.3 y se conoce su identificador (PA-03). |
| Datos de entrada | D-005 (actualización parcial de BA-005B con el correo de BA-005A) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se rechaza la actualización, se informa la duplicidad y ambas cuentas conservan sus datos sin cambios. |
| Postcondición | BA-005A y BA-005B conservan sus datos. |
| Evidencia requerida | Solicitud y respuesta; consultas de ambas cuentas antes y después. |

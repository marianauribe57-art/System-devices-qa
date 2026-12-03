# USR-ACT-007 · Rechazar la actualización de un usuario inexistente

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-007.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-007 |
| Nombre | Rechazar la actualización de un usuario inexistente |
| Descripción | Verificar que el servicio informa que el usuario no existe y que no se crea ni se modifica ninguna cuenta. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: CA-HU-012-05 |
| Escenario | ESC-USR-ACT-007 · Rechazar la actualización de un usuario inexistente · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia y tabla de decisión |
| Prioridad | Alta |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Se dispone de un identificador que no corresponde a ningún usuario registrado (PA-03). |
| Datos de entrada | D-007A (actualización completa) y D-007B (actualización parcial), ambas con un identificador inexistente (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se informa que el usuario no existe y no se crea ni se modifica ninguna cuenta por esas solicitudes. |
| Postcondición | No hay cuentas nuevas ni cambios en las existentes. |
| Evidencia requerida | Solicitudes y respuestas; lista de usuarios antes y después. |

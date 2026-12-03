# USR-ACT-015 · Verificar que los cambios aceptados permanecen tras reiniciar el servicio

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ACT-015.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ACT-015 |
| Nombre | Verificar que los cambios aceptados permanecen tras reiniciar el servicio |
| Descripción | Verificar que un cambio aceptado permanece después de reiniciar el servicio y que un rechazo conserva los registros previos. |
| Número de orden de ejecución | 16 |
| Requerimiento asociado | RF-012 · HU-012 · Criterio: RNF-003 / CC-___ |
| Escenario | ESC-USR-ACT-015 · Persistencia de los cambios aceptados · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de persistencia (RNF-003) |
| Prioridad | Media |
| Precondición | 1. El servicio de gestión está disponible.<br>2. Existe las cuentas BA-015A y BA-015B con los datos base de 2.3 y se conoce su identificador (PA-03).<br>3. El equipo de desarrollo puede reiniciar el servicio en el ambiente de pruebas (PA-09). |
| Datos de entrada | D-015A (cambio de nombre válido) y D-015B (correo de otra cuenta) (filas de [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Después del reinicio, BA-015A conserva el cambio aceptado de D-015A y su correo original; el rechazo de D-015B no alteró ninguna cuenta. |
| Postcondición | BA-015A tiene el nombre de D-015A; BA-015B conserva sus datos. |
| Evidencia requerida | Respuestas de ambos envíos; consultas antes y después del reinicio; constancia del reinicio. |

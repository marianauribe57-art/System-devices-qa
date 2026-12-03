# USR-CONS-019 · Mostrar la fecha de alta en español y en hora local

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-019.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-019 |
| Nombre | Mostrar la fecha de alta en español y en hora local |
| Descripción | Verificar que la fecha de alta se presenta en español y en la hora local, manteniendo el mismo instante en dos zonas horarias. |
| Número de orden de ejecución | 18 de 20 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Condición de calidad: **RNF-007 / CC-013** |
| Escenario | ESC-USR-CONS-019 · Fecha de alta en hora local · Calidad (no funcional) |
| Tipo de prueba y técnica | No funcional (presentación) · Caja negra · Comparación en dos zonas horarias |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Herramientas de desarrollador del navegador con la opción **Sensors** (zona horaria) disponible. |
| Datos de entrada | Filtros `administrador` + `activa`; cuenta Gloria Herrera con alta `2026-02-25T03:30:00Z` (D-019, ZH-1, ZH-2). |
| Resultado esperado | En Bogotá se ve una fecha en español que corresponde al 24 feb 2026, 22:30; en Madrid, una que corresponde al 25 feb 2026, 04:30. Ambas representan el mismo instante. El formato exacto no lo define la ficha: se anota tal como aparece. |
| Postcondición | Se restablece la zona horaria America/Bogota. |
| Evidencia requerida | Captura en cada zona horaria y valor original del servicio. |
| Preguntas al PO relacionadas | PA-04 |

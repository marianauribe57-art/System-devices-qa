# USR-CONS-019 · Mostrar la fecha de alta en español y en hora local

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-019.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-019 |
| Nombre | Mostrar la fecha de alta en español y en hora local |
| Descripción | Verificar que la fecha de alta se presenta en español y en la hora local, manteniendo el mismo instante en dos zonas horarias. |
| Número de orden de ejecución | 18 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Condición de calidad: **RNF-007 / CC-013** |
| Escenario | ESC-USR-CONS-019 · Fecha de alta en hora local · Calidad (no funcional) |
| Tipo de prueba y técnica | No funcional (presentación) · Caja negra · Comparación en dos zonas horarias |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Reloj del sistema configurable entre America/Bogota y Europe/Madrid. |
| Datos de entrada | Filtros `administrador` + `activa`; cuenta Gloria Herrera con alta `2026-02-25T03:30:00Z` (D-019, ZH-1, ZH-2). |
| Resultado esperado | En Bogotá la fecha se ve como 24 de febrero de 2026, 22:30; en Madrid, como 25 de febrero de 2026, 04:30. Ambas están en español y representan el mismo instante. El formato exacto no lo define la ficha. |
| Postcondición | Se restablece la zona horaria America/Bogota. |
| Evidencia requerida | Captura en cada zona horaria y valor original del servicio. |
| Preguntas al PO relacionadas | PA-04 |

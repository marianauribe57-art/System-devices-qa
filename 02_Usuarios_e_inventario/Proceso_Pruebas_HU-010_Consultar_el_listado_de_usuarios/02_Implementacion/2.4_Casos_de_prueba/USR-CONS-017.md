# USR-CONS-017 · Identificar controles y avisos con lector de pantalla

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-017.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-017 |
| Nombre | Identificar controles y avisos con lector de pantalla |
| Descripción | Verificar que el lector de pantalla anuncia las etiquetas de los controles, la carga, la cuenta destacada y el listado vacío. |
| Número de orden de ejecución | 16 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Condición de calidad: **RNF-004 / CC-008** |
| Escenario | ESC-USR-CONS-017 · Uso con lector de pantalla · Calidad (no funcional) |
| Tipo de prueba y técnica | No funcional (accesibilidad) · Caja negra · Recorrido con lector de pantalla |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. NVDA activo. |
| Datos de entrada | Consulta `soporte` + `activa` y luego `administrador` + `inactiva` (D-017). |
| Resultado esperado | NVDA lee la etiqueta de rol, estado, botón de consulta, campo y sentido del orden; anuncia la carga; indica que la fila de Daniel Estrada es la cuenta actual; y anuncia el listado vacío en la segunda consulta. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Registro de lo que lee NVDA (visor de voz) o grabación de audio. |
| Preguntas al PO relacionadas | PA-05 |

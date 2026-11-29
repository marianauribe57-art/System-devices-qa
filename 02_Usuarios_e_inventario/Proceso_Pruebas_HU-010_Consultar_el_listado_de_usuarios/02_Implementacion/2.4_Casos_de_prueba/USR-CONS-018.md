# USR-CONS-018 · Leer y operar el listado en computador y en teléfono móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-018.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-018 |
| Nombre | Leer y operar el listado en computador y en teléfono móvil |
| Descripción | Verificar que el listado y sus controles se leen y se usan en ambos tamaños de pantalla. |
| Número de orden de ejecución | 17 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Condición de calidad: **RNF-005 / CC-010** |
| Escenario | ESC-USR-CONS-018 · Adaptación a computador y móvil · Calidad (no funcional) |
| Tipo de prueba y técnica | No funcional (usabilidad) · Caja negra · Recorrido en dos tamaños |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Consulta `usuario` + `activa`, orden por nombre ascendente, en 1366 × 768 (TAM-PC) y en 375 × 812 (TAM-MOV) (D-018). |
| Resultado esperado | En ambos tamaños se leen las 3 cuentas y sus datos sin texto cortado, y se pueden usar filtros, orden y botón de consulta; ninguna acción queda oculta. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura en cada tamaño. |
| Preguntas al PO relacionadas | Ninguna |

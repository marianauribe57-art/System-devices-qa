# USR-CONS-012 · Recuperar los filtros al abrir el enlace filtrado en otra pestaña

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-012.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-012 |
| Nombre | Recuperar los filtros al abrir el enlace filtrado en otra pestaña |
| Descripción | Verificar que al abrir la dirección filtrada en otra pestaña se recuperan los mismos filtros y resultados. |
| Número de orden de ejecución | 12 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-06** |
| Escenario | ESC-USR-CONS-012 · Apertura del enlace filtrado en otra pestaña · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Consulta `soporte` + `inactiva` aplicada. |
| Datos de entrada | Dirección copiada con filtros `soporte` + `inactiva`, abierta en una pestaña nueva del mismo navegador (D-012). |
| Resultado esperado | La pestaña nueva muestra los filtros `soporte` e `inactiva` y el listado con solo Felipe Gómez. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura de ambas pestañas con la misma dirección. |
| Preguntas al PO relacionadas | PA-01 |

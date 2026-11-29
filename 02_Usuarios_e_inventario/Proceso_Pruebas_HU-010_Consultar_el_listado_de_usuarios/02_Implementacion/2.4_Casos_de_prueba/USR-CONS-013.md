# USR-CONS-013 · Recuperar la consulta anterior al regresar con Atrás

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-013.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-013 |
| Nombre | Recuperar la consulta anterior al regresar con Atrás |
| Descripción | Verificar que al usar Atrás se recupera la consulta de la dirección anterior y no la de la última visita. |
| Número de orden de ejecución | 13 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-06** |
| Escenario | ESC-USR-CONS-013 · Regreso con Atrás entre dos consultas · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Consulta A: `usuario` + `activa` (D-013A). Consulta B: `soporte` + `inactiva` (D-013B). Acción: botón Atrás del navegador. |
| Resultado esperado | Después de Atrás, los controles muestran `usuario` y `activa` y el listado muestra Andrea Bonilla, Bruno Cardona y Hernán Ibarra (no Felipe Gómez). |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Captura de la dirección y del listado después de Atrás. |
| Preguntas al PO relacionadas | PA-01 |

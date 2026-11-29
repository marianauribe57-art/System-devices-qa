# USR-CONS-004 · Ordenar el listado por fecha de alta en sentido ascendente y descendente

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-004.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-004 |
| Nombre | Ordenar el listado por fecha de alta en sentido ascendente y descendente |
| Descripción | Verificar que el listado se ordena por fecha de alta en ambos sentidos sin modificar los datos de las cuentas. |
| Número de orden de ejecución | 6 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-02** · RNF-007 |
| Escenario | ESC-USR-CONS-004 · Orden por fecha de alta, ascendente y descendente · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Combinación campo × sentido |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Consulta `usuario` + `activa` aplicada (3 resultados). |
| Datos de entrada | Orden: `fecha de alta` ascendente (D-004A) y luego descendente (D-004B). |
| Resultado esperado | Ascendente: Bruno Cardona (15 ene 2026) → Hernán Ibarra (2 mar 2026) → Andrea Bonilla (12 jun 2026). Descendente: el orden inverso. El orden es distinto al de nombre y los datos de cada fila no cambian. |
| Postcondición | Los datos de las 3 cuentas son iguales a los de [2.3](../2.3_Datos_de_prueba.md). |
| Evidencia requerida | Captura de cada orden. |
| Preguntas al PO relacionadas | PA-03, PA-04 |

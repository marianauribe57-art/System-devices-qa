# USR-CONS-003 · Ordenar el listado por nombre en sentido ascendente y descendente

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-003.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-003 |
| Nombre | Ordenar el listado por nombre en sentido ascendente y descendente |
| Descripción | Verificar que el listado se ordena por nombre en ambos sentidos sin modificar los datos de las cuentas. |
| Número de orden de ejecución | 5 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-02** |
| Escenario | ESC-USR-CONS-003 · Orden por nombre, ascendente y descendente · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Combinación campo × sentido |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte.<br>3. Consulta `usuario` + `activa` aplicada (3 resultados). |
| Datos de entrada | Orden: `nombre` ascendente (D-003A) y luego `nombre` descendente (D-003B). |
| Resultado esperado | Ascendente: Andrea Bonilla → Bruno Cardona → Hernán Ibarra. Descendente: Hernán Ibarra → Bruno Cardona → Andrea Bonilla. Nombre, correo, rol, estado y fecha de alta de cada fila no cambian. |
| Postcondición | Los datos de las 3 cuentas son iguales a los de [2.3](../2.3_Datos_de_prueba.md). |
| Evidencia requerida | Captura de cada orden. |
| Preguntas al PO relacionadas | PA-03, PA-04, PA-08 |

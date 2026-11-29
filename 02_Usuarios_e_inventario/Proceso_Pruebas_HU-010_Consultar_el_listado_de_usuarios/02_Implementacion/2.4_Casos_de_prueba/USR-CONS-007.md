# USR-CONS-007 · Solicitar inicio de sesión al abrir Usuarios sin sesión vigente

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-007.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-007 |
| Nombre | Solicitar inicio de sesión al abrir Usuarios sin sesión vigente |
| Descripción | Verificar que sin sesión vigente no se muestran cuentas y se solicita iniciar sesión. |
| Número de orden de ejecución | 1 de 19 (ver [3.1 Preparación de la ejecución](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-04** · RNF-002 |
| Escenario | ESC-USR-CONS-007 · Ingreso a Usuarios sin sesión vigente · Excepción (error path) |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (sesión) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Navegador sin sesión iniciada en Device Systems (sesión cerrada o ventana privada nueva). |
| Datos de entrada | Sin sesión. Acción: abrir la pantalla Usuarios desde el menú o escribiendo su dirección (D-007). |
| Resultado esperado | No se muestra ninguna cuenta y la aplicación solicita iniciar sesión. |
| Postcondición | Las 8 cuentas siguen igual; no hay sesión iniciada. |
| Evidencia requerida | Captura de la pantalla resultante. |
| Preguntas al PO relacionadas | Ninguna |

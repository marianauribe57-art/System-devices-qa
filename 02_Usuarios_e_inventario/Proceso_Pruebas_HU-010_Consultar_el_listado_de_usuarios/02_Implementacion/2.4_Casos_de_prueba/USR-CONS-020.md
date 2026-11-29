# USR-CONS-020 · Solicitar inicio de sesión cuando la sesión deja de estar vigente

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-CONS-020.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-CONS-020 |
| Nombre | Solicitar inicio de sesión cuando la sesión deja de estar vigente |
| Descripción | Verificar que, después de cerrar la sesión, volver a la pantalla Usuarios (con Atrás o recargando) no muestra cuentas y solicita iniciar sesión. |
| Número de orden de ejecución | 19 de 20 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-010 · HU-010 · Criterio: **CA-HU-010-04** · RNF-002 / CC-003 |
| Escenario | ESC-USR-CONS-020 · Sesión que deja de ser vigente durante la consulta · Excepción (error path) |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (sesión) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); base restaurada al punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) con las 8 cuentas ficticias.<br>2. Sesión iniciada con U-04 Daniel Estrada (`daniel.estrada@devsys.test` / contraseña de prueba `Consulta2026`), rol soporte. |
| Datos de entrada | Consulta `usuario` + `activa` con sesión; luego **cerrar sesión** y volver a Usuarios con el botón Atrás y después recargando (D-020). |
| Resultado esperado | En los dos intentos (Atrás y recarga) no se muestra ninguna cuenta y la aplicación solicita iniciar sesión. |
| Postcondición | Las 8 cuentas siguen igual; no queda sesión iniciada. |
| Evidencia requerida | Captura después de Atrás y después de recargar. |
| Preguntas al PO relacionadas | Ninguna |

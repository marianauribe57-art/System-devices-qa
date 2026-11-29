# Índice de casos y scripts · HU-010

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Plantilla de caso](_Plantilla_Caso.md) · [Plantilla de script](../2.5_Scripts_de_prueba/_Plantilla_Script.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo. Los casos **no** llevan prefijo «CP»; los scripts sí llevan «SCR».

La tabla está en **orden de ejecución**: primero los casos sin sesión, luego los que usan la sesión de U-04, después USR-CONS-020 (que cierra la sesión) y al final USR-CONS-014, que agota el límite de consultas del minuto.

| Orden | Caso | Nombre | Escenario | Criterio | Prioridad | Script |
|---:|---|---|---|---|---|---|
| 1 | [USR-CONS-007](USR-CONS-007.md) | Solicitar inicio de sesión al abrir Usuarios sin sesión vigente | Excepción (error path) | CA-HU-010-04 | Alta | [SCR-USR-CONS-007](../2.5_Scripts_de_prueba/SCR-USR-CONS-007.md) |
| 2 | [USR-CONS-008](USR-CONS-008.md) | Rechazar la solicitud directa al servicio de consulta sin sesión | Excepción (error path) | CA-HU-010-04 | Alta | [SCR-USR-CONS-008](../2.5_Scripts_de_prueba/SCR-USR-CONS-008.md) |
| 3 | [USR-CONS-001](USR-CONS-001.md) | Consultar usuarios filtrando por rol usuario y estado activa | Básico (happy path) | CA-HU-010-01 | Alta | [SCR-USR-CONS-001](../2.5_Scripts_de_prueba/SCR-USR-CONS-001.md) |
| 4 | [USR-CONS-002](USR-CONS-002.md) | Mantener los resultados al cambiar un filtro sin pulsar el botón de consulta | Alterno | CA-HU-010-01 | Alta | [SCR-USR-CONS-002](../2.5_Scripts_de_prueba/SCR-USR-CONS-002.md) |
| 5 | [USR-CONS-003](USR-CONS-003.md) | Ordenar el listado por nombre en sentido ascendente y descendente | Alterno | CA-HU-010-02 | Media | [SCR-USR-CONS-003](../2.5_Scripts_de_prueba/SCR-USR-CONS-003.md) |
| 6 | [USR-CONS-004](USR-CONS-004.md) | Ordenar el listado por fecha de alta en sentido ascendente y descendente | Alterno | CA-HU-010-02 | Media | [SCR-USR-CONS-004](../2.5_Scripts_de_prueba/SCR-USR-CONS-004.md) |
| 7 | [USR-CONS-005](USR-CONS-005.md) | Destacar la cuenta actual cuando forma parte del resultado | Alterno | CA-HU-010-03 | Media | [SCR-USR-CONS-005](../2.5_Scripts_de_prueba/SCR-USR-CONS-005.md) |
| 8 | [USR-CONS-006](USR-CONS-006.md) | Excluir la cuenta actual cuando no cumple los filtros | Alterno | CA-HU-010-03 | Media | [SCR-USR-CONS-006](../2.5_Scripts_de_prueba/SCR-USR-CONS-006.md) |
| 9 | [USR-CONS-009](USR-CONS-009.md) | Informar listado vacío cuando los filtros no tienen coincidencias | Alterno | CA-HU-010-05 | Alta | [SCR-USR-CONS-009](../2.5_Scripts_de_prueba/SCR-USR-CONS-009.md) |
| 10 | [USR-CONS-010](USR-CONS-010.md) | Informar error de consulta cuando el servicio falla | Excepción (error path) | CA-HU-010-05 | Alta | [SCR-USR-CONS-010](../2.5_Scripts_de_prueba/SCR-USR-CONS-010.md) |
| 11 | [USR-CONS-011](USR-CONS-011.md) | Conservar los filtros al recargar la página | Alterno | CA-HU-010-06 | Media | [SCR-USR-CONS-011](../2.5_Scripts_de_prueba/SCR-USR-CONS-011.md) |
| 12 | [USR-CONS-012](USR-CONS-012.md) | Recuperar los filtros al abrir el enlace filtrado en otra pestaña | Alterno | CA-HU-010-06 | Media | [SCR-USR-CONS-012](../2.5_Scripts_de_prueba/SCR-USR-CONS-012.md) |
| 13 | [USR-CONS-013](USR-CONS-013.md) | Recuperar la consulta anterior al regresar con Atrás | Alterno | CA-HU-010-06 | Media | [SCR-USR-CONS-013](../2.5_Scripts_de_prueba/SCR-USR-CONS-013.md) |
| 14 | [USR-CONS-015](USR-CONS-015.md) | Verificar que el listado no muestra contraseñas legibles | Calidad (no funcional) | RNF-001 / CC-001 | Alta | [SCR-USR-CONS-015](../2.5_Scripts_de_prueba/SCR-USR-CONS-015.md) |
| 15 | [USR-CONS-016](USR-CONS-016.md) | Operar filtros, orden y botón de consulta solo con teclado | Calidad (no funcional) | RNF-004 / CC-007 | Media | [SCR-USR-CONS-016](../2.5_Scripts_de_prueba/SCR-USR-CONS-016.md) |
| 16 | [USR-CONS-017](USR-CONS-017.md) | Identificar controles y avisos con lector de pantalla | Calidad (no funcional) | RNF-004 / CC-008 | Media | [SCR-USR-CONS-017](../2.5_Scripts_de_prueba/SCR-USR-CONS-017.md) |
| 17 | [USR-CONS-018](USR-CONS-018.md) | Leer y operar el listado en computador y en teléfono móvil | Calidad (no funcional) | RNF-005 / CC-010 | Media | [SCR-USR-CONS-018](../2.5_Scripts_de_prueba/SCR-USR-CONS-018.md) |
| 18 | [USR-CONS-019](USR-CONS-019.md) | Mostrar la fecha de alta en español y en hora local | Calidad (no funcional) | RNF-007 / CC-013 | Media | [SCR-USR-CONS-019](../2.5_Scripts_de_prueba/SCR-USR-CONS-019.md) |
| 19 | [USR-CONS-020](USR-CONS-020.md) | Solicitar inicio de sesión cuando la sesión deja de estar vigente | Excepción (error path) | CA-HU-010-04 | Alta | [SCR-USR-CONS-020](../2.5_Scripts_de_prueba/SCR-USR-CONS-020.md) |
| 20 | [USR-CONS-014](USR-CONS-014.md) | Rechazar la consulta número 31 dentro del mismo minuto | Excepción (error path) | CA-HU-010-07 | Alta | [SCR-USR-CONS-014](../2.5_Scripts_de_prueba/SCR-USR-CONS-014.md) |

Total: **20 casos** y **20 scripts** · 1 básico · 9 alternos · 5 de excepción · 5 de calidad.

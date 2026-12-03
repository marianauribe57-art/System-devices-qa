# Índice de casos y scripts · HU-013

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Plantilla de caso](_Plantilla_Caso.md) · [Plantilla de script](../2.5_Scripts_de_prueba/_Plantilla_Script.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo. Los casos **no** llevan prefijo «CP»; los scripts sí llevan «SCR».

La tabla está en **orden de ejecución**: primero los casos que no cambian datos (recorrido web, identificadores no válidos y rechazos), luego las eliminaciones aceptadas, y al final 011 y 010, que comparten el reinicio del servicio. Así se corre todo **sin restaurar la base entre casos**.

| Orden | Caso | Nombre | Escenario | Criterio | Prioridad | Script |
|---:|---|---|---|---|---|---|
| 1 | [USR-ELI-014](USR-ELI-014.md) | Comprobar que la aplicación web no ofrece eliminar usuarios con ningún rol | Calidad y restricciones | Regla 22 | Media | [SCR-USR-ELI-014](../2.5_Scripts_de_prueba/SCR-USR-ELI-014.md) |
| 2 | [USR-ELI-009](USR-ELI-009.md) | Informar la situación al eliminar con un identificador vacío o no válido | Excepción (error path) | CA-HU-013-04 | Media | [SCR-USR-ELI-009](../2.5_Scripts_de_prueba/SCR-USR-ELI-009.md) |
| 3 | [USR-ELI-007](USR-ELI-007.md) | Informar que el usuario no existe al eliminar con un identificador sin cuenta | Excepción (error path) | CA-HU-013-04 | Alta | [SCR-USR-ELI-007](../2.5_Scripts_de_prueba/SCR-USR-ELI-007.md) |
| 4 | [USR-ELI-002](USR-ELI-002.md) | Rechazar la eliminación de un usuario con un préstamo activo | Alterno | CA-HU-013-02 | Alta | [SCR-USR-ELI-002](../2.5_Scripts_de_prueba/SCR-USR-ELI-002.md) |
| 5 | [USR-ELI-003](USR-ELI-003.md) | Rechazar la eliminación de un usuario con un préstamo vencido | Alterno | CA-HU-013-02 | Alta | [SCR-USR-ELI-003](../2.5_Scripts_de_prueba/SCR-USR-ELI-003.md) |
| 6 | [USR-ELI-004](USR-ELI-004.md) | Rechazar la eliminación de un usuario con un solo préstamo devuelto | Alterno | CA-HU-013-03 | Alta | [SCR-USR-ELI-004](../2.5_Scripts_de_prueba/SCR-USR-ELI-004.md) |
| 7 | [USR-ELI-005](USR-ELI-005.md) | Rechazar la eliminación de un usuario que devolvió todos sus préstamos | Alterno | CA-HU-013-03 | Alta | [SCR-USR-ELI-005](../2.5_Scripts_de_prueba/SCR-USR-ELI-005.md) |
| 8 | [USR-ELI-006](USR-ELI-006.md) | Rechazar la eliminación de un usuario con préstamos en curso y devueltos | Alterno | CA-HU-013-02 | Alta | [SCR-USR-ELI-006](../2.5_Scripts_de_prueba/SCR-USR-ELI-006.md) |
| 9 | [USR-ELI-013](USR-ELI-013.md) | Relacionar el aviso de un rechazo con su registro de operaciones | Calidad y restricciones | RNF-008 / CC-014–015 | Media | [SCR-USR-ELI-013](../2.5_Scripts_de_prueba/SCR-USR-ELI-013.md) |
| 10 | [USR-ELI-001](USR-ELI-001.md) | Eliminar un usuario sin préstamos asociados | Básico (happy path) | CA-HU-013-01 | Alta | [SCR-USR-ELI-001](../2.5_Scripts_de_prueba/SCR-USR-ELI-001.md) |
| 11 | [USR-ELI-008](USR-ELI-008.md) | Informar que la cuenta no existe al eliminar dos veces el mismo usuario | Excepción (error path) | CA-HU-013-04 | Media | [SCR-USR-ELI-008](../2.5_Scripts_de_prueba/SCR-USR-ELI-008.md) |
| 12 | [USR-ELI-012](USR-ELI-012.md) | Identificar en el registro de operaciones una eliminación aceptada | Calidad y restricciones | RNF-008 / CC-014 | Media | [SCR-USR-ELI-012](../2.5_Scripts_de_prueba/SCR-USR-ELI-012.md) |
| 13 | [USR-ELI-011](USR-ELI-011.md) | Conservar el usuario y su historial después de un rechazo y un reinicio | Calidad y restricciones | RNF-003 / CC-006 | Alta | [SCR-USR-ELI-011](../2.5_Scripts_de_prueba/SCR-USR-ELI-011.md) |
| 14 | [USR-ELI-010](USR-ELI-010.md) | Conservar la eliminación después de reiniciar el servicio | Calidad y restricciones | RNF-003 / CC-004 | Alta | [SCR-USR-ELI-010](../2.5_Scripts_de_prueba/SCR-USR-ELI-010.md) |

**Total: 14 casos y 14 scripts · 1 básico · 5 alternos · 3 de excepción · 5 de calidad y restricciones.** Estado de ejecución de todos: **No ejecutado**.

# Índice de casos y scripts · HU-012

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Plantilla de caso](_Plantilla_Caso.md) · [Plantilla de script](../2.5_Scripts_de_prueba/_Plantilla_Script.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo.

> Para crear un caso: copia `_Plantilla_Caso.md` como `USR-ACT-NNN.md`; para su script, copia `_Plantilla_Script.md` como `SCR-USR-ACT-NNN.md`.

| Orden | Caso | Nombre | Escenario | Prioridad | Script |
|---:|---|---|---|---|---|
| 1 | USR-ACT-001 | Actualizar completamente un usuario con datos válidos | ESC-USR-ACT-001 | Alta | SCR-USR-ACT-001 |
| 2 | USR-ACT-002 | Actualizar parcialmente un usuario conservando los datos no enviados | ESC-USR-ACT-002 | Alta | SCR-USR-ACT-002 |
| 3 | USR-ACT-003 | Actualizar el nombre con 3 y con 50 caracteres | ESC-USR-ACT-003 | Media | SCR-USR-ACT-003 |
| 4 | USR-ACT-004 | Actualizar la contraseña con 8 y con 72 caracteres | ESC-USR-ACT-004 | Media | SCR-USR-ACT-004 |
| 5 | USR-ACT-005 | Rechazar el correo de otra cuenta | ESC-USR-ACT-005 | Alta | SCR-USR-ACT-005 |
| 6 | USR-ACT-006 | Rechazar una actualización parcial vacía | ESC-USR-ACT-006 | Media | SCR-USR-ACT-006 |
| 7 | USR-ACT-007 | Rechazar la actualización de un usuario inexistente | ESC-USR-ACT-007 | Alta | SCR-USR-ACT-007 |
| 8 | USR-ACT-008 | Rechazar nombre fuera de 3 a 50 caracteres | ESC-USR-ACT-008 | Media | SCR-USR-ACT-008 |
| 9 | USR-ACT-009 | Rechazar correo no válido | ESC-USR-ACT-009 | Media | SCR-USR-ACT-009 |
| 10 | USR-ACT-010 | Rechazar rol no admitido | ESC-USR-ACT-010 | Media | SCR-USR-ACT-010 |
| 11 | USR-ACT-011 | Rechazar contraseña con longitud no admitida | ESC-USR-ACT-011 | Media | SCR-USR-ACT-011 |
| 12 | USR-ACT-012 | Rechazar contraseña sin mayúscula, minúscula o número | ESC-USR-ACT-012 | Media | SCR-USR-ACT-012 |
| 13 | USR-ACT-013 | Rechazar contraseña con espacios o con el nombre | ESC-USR-ACT-013 | Media | SCR-USR-ACT-013 |
| 14 | USR-ACT-014 | Verificar que la contraseña no se revela al actualizar | ESC-USR-ACT-014 | Alta | SCR-USR-ACT-014 |
| 16 | USR-ACT-015 | Verificar que los cambios aceptados permanecen tras reiniciar el servicio | ESC-USR-ACT-015 | Media | SCR-USR-ACT-015 |
| 15 | USR-ACT-016 | Verificar que la respuesta permite identificar la atención | ESC-USR-ACT-016 | Media | SCR-USR-ACT-016 |

Total: **16 casos** y **16 scripts**. El caso USR-ACT-015 se ejecuta al final porque requiere reiniciar el servicio.

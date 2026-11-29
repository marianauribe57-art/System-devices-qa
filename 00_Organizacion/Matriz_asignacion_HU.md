# Matriz de asignación de HU · Grupo 3

[Volver al índice](../README.md)

Permite comprobar que **ninguna HU falte ni se duplique** (guía EV05, Producto de equipo).

## Diseño (grupo autor)

| HU | Nombre | Ficha | Código `MOD-FUN` | Responsable de diseño | Rama | Pull Request | Revisor asignado (Grupo 2) |
|---|---|---|---|---|---|---|---|
| HU-010 | Consultar el listado de usuarios | [pp. 20–21](https://drive.google.com/file/d/17e-MEt2nUdSJkBzLidaCouI2NoPE9KEr/view) | `USR-CONS` | Mariana Uribe Muñoz | `qa/hu-010` | Pendiente | Pendiente |
| HU-011 | Crear usuarios desde el servicio | [pp. 22–23](https://drive.google.com/file/d/17e-MEt2nUdSJkBzLidaCouI2NoPE9KEr/view) | `USR-CRE` | Davier Andrés Quinto Bejarano | `qa/hu-011` | Pendiente | Pendiente |
| HU-012 | Actualizar usuarios desde el servicio | [pp. 24–25](https://drive.google.com/file/d/17e-MEt2nUdSJkBzLidaCouI2NoPE9KEr/view) | `USR-ACT` | Davier Andrés Quinto Bejarano | `qa/hu-012` | Pendiente | Pendiente |
| HU-013 | Eliminar usuarios sin préstamos | [pp. 26–27](https://drive.google.com/file/d/17e-MEt2nUdSJkBzLidaCouI2NoPE9KEr/view) | `USR-ELI` | Ismael Mira Correa | `qa/hu-013` | Pendiente | Pendiente |
| HU-022 | Consultar el historial de un usuario | [pp. 46–47](https://drive.google.com/file/d/17e-MEt2nUdSJkBzLidaCouI2NoPE9KEr/view) | `PRE-HUS` | Diego Andrés Rojas Quintero | `qa/hu-022` | Pendiente | Pendiente |
| HU-024 | Consultar Mis préstamos | [pp. 50–51](https://drive.google.com/file/d/17e-MEt2nUdSJkBzLidaCouI2NoPE9KEr/view) | `PRE-MIS` | Diego Andrés Rojas Quintero | `qa/hu-024` | Pendiente | Pendiente |

## Acuerdo de códigos de módulo y función (`MOD-FUN`)

Acordado por el Grupo 3 para que cada HU tenga un prefijo **único** en casos (`MOD-FUN-NNN`, sin «CP»), scripts (`SCR-MOD-FUN-NNN`) y escenarios (`ESC-MOD-FUN-NNN`). Cada responsable copia su fila en la sección 4 de `00_Nomenclatura.md` de su carpeta.

| Código | Módulo | Historias del módulo (PDF de fichas) |
|---|---|---|
| `USR` | Usuarios | HU-010 a HU-013 |
| `PRE` | Préstamos | HU-018 a HU-024 |

| HU | Verbo principal de la historia | Código `FUN` | Prefijo | Ejemplo de caso · script |
|---|---|---|---|---|
| HU-010 | Consultar el listado de usuarios | `CONS` | `USR-CONS` | `USR-CONS-001` · `SCR-USR-CONS-001` |
| HU-011 | Crear usuarios | `CRE` | `USR-CRE` | `USR-CRE-001` · `SCR-USR-CRE-001` |
| HU-012 | Actualizar usuarios | `ACT` | `USR-ACT` | `USR-ACT-001` · `SCR-USR-ACT-001` |
| HU-013 | Eliminar usuarios sin préstamos | `ELI` | `USR-ELI` | `USR-ELI-001` · `SCR-USR-ELI-001` |
| HU-022 | Consultar el **h**istorial de un **us**uario | `HUS` | `PRE-HUS` | `PRE-HUS-001` · `SCR-PRE-HUS-001` |
| HU-024 | Consultar **Mis** préstamos | `MIS` | `PRE-MIS` | `PRE-MIS-001` · `SCR-PRE-MIS-001` |

**Reglas del acuerdo**
1. Módulos y verbos tomados de la tabla de códigos del ejemplo del instructor (`Ejemplo_Proceso_Pruebas_HU-001`, `00_Nomenclatura.md` §4): `USR` = Usuarios, `PRE` = Préstamos, `CONS`, `CRE`, `ACT`, `ELI`.
2. La guía muestra `USU-ELI-003` como ilustración de HU-013. El grupo usa `USR`, porque es el código de módulo de la tabla oficial del ejemplo y así todo Device Systems usa los mismos módulos. HU-013 queda `USR-ELI`.
3. HU-022 y HU-024 son dos consultas del mismo módulo, así que no pueden usar `CONS` las dos: se distinguen con `HUS` (historial de usuario) y `MIS` (Mis préstamos). `HUS` evita choques con HU-023 (historial de un dispositivo, Grupo 4).
4. Ningún prefijo se repite dentro del grupo. Los códigos no se renumeran ni se reutilizan.

## Carga por integrante

| Integrante | HU de diseño | N.º de ramas / PR |
|---|---|:-:|
| Mariana Uribe Muñoz | HU-010 | 1 |
| Davier Andrés Quinto Bejarano | HU-011, HU-012 | 2 |
| Diego Andrés Rojas Quintero | HU-022, HU-024 | 2 |
| Ismael Mira Correa | HU-013 | 1 |
| **Total** | **6 HU** | **6** |

## Revisión (el Grupo 3 revisa al Grupo 4)

> La revisión cubre **todas** las HU del Grupo 4. Nadie revisa una HU que haya diseñado (el Grupo 3 no diseña HU del Grupo 4, así que no hay cruce). Se reparte para que **todos** tengan al menos una revisión, que la guía pide mostrar en la entrega individual. Son 5 HU para 4 personas, así que una persona revisa dos: Ismael, que diseña una sola HU. *(Reparto propuesto; el equipo puede ajustarlo.)*

| HU del Grupo 4 | Nombre | Revisor del Grupo 3 |
|---|---|---|
| HU-014 | Consultar el inventario | Mariana Uribe Muñoz |
| HU-015 | Registrar dispositivos | Davier Andrés Quinto Bejarano |
| HU-016 | Editar dispositivos | Diego Andrés Rojas Quintero |
| HU-017 | Eliminar dispositivos sin historial | Ismael Mira Correa |
| HU-023 | Consultar el historial de un dispositivo | Ismael Mira Correa |

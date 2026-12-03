# Acta de refinamiento · Sprint 1 · Grupo 3

> **PARCIAL** – contiene las preguntas de HU-010. Cada responsable agrega las de su HU en su propia rama.

[Volver al índice](../README.md)

| Campo | Valor |
|---|---|
| Fecha | ___ |
| Participantes | Mariana Uribe Muñoz, Davier Andrés Quinto Bejarano (líder), Diego Andrés Rojas Quintero, Ismael Mira Correa · Product Owner: instructor Carlos Navia |
| Objetivo | Aclarar las dudas que afectan el diseño antes de comprometer cada HU (DoR, punto 4) |

> **Regla (guía EV05, Fase 2):** no convertir una suposición en requisito. Mientras el PO no responda, cada pregunta lleva una **interpretación provisional** con la que se diseña, y queda registrada.

## HU-010 Consultar el listado de usuarios · Responsable: Mariana Uribe Muñoz

| ID | Pregunta para el Product Owner | Por qué importa (origen) | Interpretación provisional | Respuesta del PO |
|---|---|---|---|---|
| PA-01 | ¿Qué valores tiene el filtro **estado**? La ficha no los enumera. | CA-HU-010-01 · regla 29 | Se usan «activa» (HU-001 crea cuentas activas) e «inactiva» (CA-HU-002-04 «Cuenta inactiva»), que se confirman antes de ejecutar. | ___ |
| PA-02 | ¿Rol y estado son **obligatorios** para consultar, o existe una opción «todos»? | CA-HU-010-01 habla de seleccionar «un rol y un estado» | Se prueba siempre con un rol y un estado seleccionados. La opción «todos» queda fuera hasta que se defina. | ___ |
| PA-03 | ¿Cambiar el **orden** (campo o sentido) ejecuta la consulta de inmediato, o también requiere pulsar el botón? | La regla 30 habla de filtros; CA-HU-010-02 no menciona el botón | Se verifica solo el resultado ordenado. No se afirma si el cambio de orden genera o no una solicitud. | ___ |
| PA-04 | ¿Qué **columnas** muestra el listado (nombre, correo, rol, estado, fecha de alta)? | La ficha menciona nombre, fecha de alta, rol y estado, pero no lista columnas | Se verifican rol, estado, nombre y fecha de alta, porque los usan filtros y orden. | ___ |
| PA-05 | ¿Cómo se **destaca** la cuenta actual? ¿El lector de pantalla debe anunciar la cuenta destacada? | CA-HU-010-03 · RNF-004 | Se acepta cualquier marca visible que la distinga de las demás filas. El anuncio por lector no se verifica hasta que el PO lo confirme: RNF-004 solo pide controles identificables y anuncios de carga y avisos. | ___ |
| PA-06 | El límite de **30 consultas por minuto**, ¿se cuenta por sesión, por persona o en total? ¿Por minuto de reloj o por ventana de 60 s? ¿Cuentan las consultas rechazadas o las de la recarga (CA-06)? | CA-HU-010-07 · RNF-006 | Se cuenta en total, desde una sola sesión, en un minuto sin otras consultas; las 31 se envían dentro del mismo minuto de reloj. | ___ |
| PA-07 | ¿Qué **mensaje** informa el exceso de consultas? | CA-HU-010-07 dice «informa la situación» sin el texto | No se inventa el texto: se verifica que exista un aviso de rechazo y que no se muestren resultados nuevos. | ___ |
| PA-08 | Al ordenar por **nombre**, ¿cómo se ordenan las tildes, las mayúsculas y los nombres repetidos? | CA-HU-010-02 | Los datos de prueba usan nombres sin empates ni tildes al inicio. | ___ |

## HU-011 Crear usuarios desde el servicio · Responsable: Davier Andrés Quinto Bejarano

| ID | Pregunta para el Product Owner | Por qué importa (origen) | Interpretación provisional | Respuesta del PO |
|---|---|---|---|---|
| PA-01 | | | | |

## HU-012 Actualizar usuarios desde el servicio · Responsable: Davier Andrés Quinto Bejarano

| ID | Pregunta para el Product Owner | Por qué importa (origen) | Interpretación provisional | Respuesta del PO |
|---|---|---|---|---|
| PA-01 | | | | |

## HU-013 Eliminar usuarios sin préstamos · Responsable: Ismael Mira Correa

| ID | Pregunta para el Product Owner | Por qué importa (origen) | Interpretación provisional | Respuesta del PO |
|---|---|---|---|---|
| PA-01 | ¿Qué **identificador** recibe el servicio para eliminar (código interno, correo u otro)? | Precondición 34 y flujo 1 no dicen cuál | Se usa el identificador con el que el servicio devuelve al usuario en la consulta (RF-010). | ___ |
| PA-02 | ¿Cuál es el **texto o la forma** de la explicación del rechazo por préstamos? ¿Distingue préstamos en curso de historial devuelto? | CA-HU-013-02 dice «se explica la restricción» sin el texto · RF-028 | No se inventa el texto: se verifica que exista una explicación del rechazo, distinta de la de usuario inexistente. | ___ |
| PA-03 | ¿Cómo informa el servicio que el **usuario no existe**? | CA-HU-013-04 dice «se informa la situación» | No se inventan códigos ni mensajes: se verifica que se informe y que nada cambie. | ___ |
| PA-04 | ¿El servicio de eliminación exige **sesión o credencial** de algún rol? | La ficha no declara RNF-002; RNF-002 dice que no se agregan restricciones de rol no definidas | Se usa el acceso al servicio que defina el ambiente; no se diseñan casos de permisos. | ___ |
| PA-05 | ¿Qué pasa con un **identificador vacío o con formato no válido**? | Precondición 34 · CA-HU-013-04 | Se espera que se informe la situación y que no se elimine ni modifique ningún usuario. | ___ |
| PA-06 | ¿Qué **consultas posteriores** deben dejar de mostrar la cuenta eliminada? | CA-HU-013-01 dice «consultas posteriores» sin nombrarlas | Se verifica con el listado de usuarios (RF-010) y con una nueva solicitud de eliminación. | ___ |
| PA-07 | ¿Existen **otros estados de préstamo** además de activo, vencido y devuelto? | Regla 19: «cualquier préstamo» | Cualquier préstamo impide eliminar; se prueban los tres estados que nombra la ficha. | ___ |
| PA-08 | ¿Cómo se **reinicia el servicio** en el ambiente de pruebas y quién lo hace? | RNF-003 pide verificar después del reinicio | Lo hace el responsable del ambiente; los casos 010 y 011 esperan esa ventana. | ___ |
| PA-09 | ¿Dónde se consulta el **registro de operaciones** y qué dato identifica la operación en la respuesta? | RNF-008 / CC-014–015 | Se verifica un identificador de la operación en la respuesta y un registro con acción, resultado y duración. | ___ |

## HU-022 Consultar el historial de un usuario · Responsable: Diego Andrés Rojas Quintero

| ID | Pregunta para el Product Owner | Por qué importa (origen) | Interpretación provisional | Respuesta del PO |
|---|---|---|---|---|
| PA-01 | | | | |

## HU-024 Consultar Mis préstamos · Responsable: Diego Andrés Rojas Quintero

| ID | Pregunta para el Product Owner | Por qué importa (origen) | Interpretación provisional | Respuesta del PO |
|---|---|---|---|---|
| PA-01 | | | | |

## Decisiones del refinamiento

| N.º | Decisión | HU | Registrada por |
|---:|---|---|---|
| 1 | | | |

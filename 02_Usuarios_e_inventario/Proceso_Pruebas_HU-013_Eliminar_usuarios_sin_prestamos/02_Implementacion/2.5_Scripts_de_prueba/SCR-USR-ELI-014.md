# SCR-USR-ELI-014 · Comprobar que la aplicación web no ofrece eliminar usuarios con ningún rol

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/USR-ELI-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-ELI-014 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar la regla 22: la eliminación solo se hace por el servicio; no hay pantallas web administrativas, perfiles nuevos ni una aprobación para saltar la restricción. |
| Caso asociado | [USR-ELI-014](../2.4_Casos_de_prueba/USR-ELI-014.md) · Regla 22 |
| Preparación (antes de empezar) | Confirmar las precondiciones del caso y que la base está en el estado esperado según el orden de ejecución de [2.3 Datos](../2.3_Datos_de_prueba.md). Datos: Sesiones de U-05 (usuario), U-06 (soporte) y U-07 (administrador) (D-014). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable. No se inventan textos ni códigos de respuesta: se registran tal como aparezcan.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Iniciar sesión con U-05 Elena Fuentes (`elena.fuentes@devsys.test` / `Clave2026e`), rol usuario. | Sesión iniciada. |
| 2 | Verificación | Recorrer el menú y la pantalla **Usuarios**. | No hay opción para eliminar usuarios ni para aprobar excepciones. |
| 3 | Paso | Cerrar sesión e iniciar con U-06 Felipe Gómez (`felipe.gomez@devsys.test` / `Clave2026f`), rol soporte. | Sesión iniciada. |
| 4 | Verificación | Recorrer el menú y la pantalla **Usuarios**. | No hay opción para eliminar usuarios ni para aprobar excepciones. |
| 5 | Paso | Cerrar sesión e iniciar con U-07 Gloria Herrera (`gloria.herrera@devsys.test` / `Clave2026g`), rol administrador. | Sesión iniciada. |
| 6 | Verificación | Recorrer el menú y la pantalla **Usuarios**. | No hay opción para eliminar usuarios ni para aprobar excepciones. |

**Estado final esperado:** Sin cambios en los datos.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia (capturas de la pantalla Usuarios y del menú con cada rol.) en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

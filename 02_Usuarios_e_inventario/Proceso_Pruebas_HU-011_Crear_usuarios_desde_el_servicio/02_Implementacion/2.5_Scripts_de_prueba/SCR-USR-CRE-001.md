# SCR-USR-CRE-001 · Crear usuario con datos válidos

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/USR-CRE-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-USR-CRE-001 |
| Descripción | Pasos y verificaciones para crear usuario con datos válidos. |
| Caso asociado | USR-CRE-001 · criterio propuesto CA-HU-011-01 |
| Antes de empezar | Confirmar endpoint, contrato, permisos, ambiente, datos ficticios y precondiciones del caso. |

> Un paso = una acción. No registrar resultados reales hasta ejecutar.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Preparar el ambiente de pruebas y autenticar un consumidor autorizado. | Ambiente y autorización disponibles; no ejecutar hasta confirmar configuración. |
| 2 | Paso | Preparar el payload con los campos obligatorios y valores ficticios válidos. | Payload conforme al contrato oficial. |
| 3 | Paso | Enviar la solicitud de creación al endpoint definido para HU-011. | La solicitud llega al servicio sin error de transporte. |
| 4 | Paso | Consultar el recurso creado mediante el mecanismo autorizado. | La consulta permite identificar el usuario creado. |
| 5 | Verificación | Comparar la respuesta con el contrato de éxito. | Código y cuerpo coinciden con el contrato aprobado. |
| 6 | Verificación | Comprobar persistencia y unicidad del registro. | Existe exactamente un usuario nuevo con los datos esperados. |

**Al terminar:** registrar Pasó / Falló / Bloqueado solo después de una corrida real en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).

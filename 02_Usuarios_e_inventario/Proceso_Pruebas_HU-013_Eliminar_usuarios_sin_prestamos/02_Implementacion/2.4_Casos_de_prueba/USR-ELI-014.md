# USR-ELI-014 · Comprobar que la aplicación web no ofrece eliminar usuarios con ningún rol

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-USR-ELI-014.md)

**Estado del artefacto:** borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | USR-ELI-014 |
| Nombre | Comprobar que la aplicación web no ofrece eliminar usuarios con ningún rol |
| Descripción | Verificar la regla 22: la eliminación solo se hace por el servicio; no hay pantallas web administrativas, perfiles nuevos ni una aprobación para saltar la restricción. |
| Número de orden de ejecución | 1 de 14 (ver el orden en el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-013 · HU-013 · Criterio: **Regla 22** |
| Escenario | ESC-USR-ELI-014 · Sin opción web ni aprobación para saltar la restricción · Calidad |
| Tipo de prueba y técnica | Funcional (restricción) · Caja negra · Recorrido de la aplicación web con cada rol |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); punto de control de [2.3 Datos](../2.3_Datos_de_prueba.md) (9 usuarios, 9 equipos y 9 préstamos ficticios) restaurado al inicio de la corrida, y casos anteriores ejecutados en el orden del índice; si el caso se corre solo, base recién restaurada.<br>2. Postman con la dirección del servicio de gestión de usuarios registrada en 2.6 y el acceso que defina el ambiente (PA-04).<br>3. Identificador del servicio de cada cuenta anotado en la tabla de 2.3 (PA-01). |
| Datos de entrada | Sesiones de U-05 (usuario), U-06 (soporte) y U-07 (administrador) (D-014). |
| Resultado esperado | Con ninguno de los tres roles aparece en la aplicación web una opción, botón o pantalla para eliminar usuarios ni para aprobar una excepción. |
| Postcondición | Sin cambios en los datos. |
| Evidencia requerida | Capturas de la pantalla Usuarios y del menú con cada rol. |
| Preguntas al PO relacionadas | — |

# Proceso de pruebas · HU-011 Crear usuarios desde el servicio

**Versión del banco:** 0.2 preliminar · **Actualización:** 03/12/2026  
**Elaborado por:** Davier Andrés Quinto Bejarano (según el README de origen)  
**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

## Objetivo

Organizar el diseño y la trazabilidad de pruebas para HU-011. Este paquete parte del ZIP de avance recibido y agrega tres casos con sus scripts, datos ficticios y matriz relacionada.

## Advertencia sobre la fuente

El ZIP original no contiene el texto completo de la historia, criterios oficiales, contrato del servicio, endpoint, códigos HTTP ni RNF. Por eso, CA-HU-011-01 a 03, el uso de `email` y las reglas de obligatoriedad/unicidad se documentan como **propuestas provisionales**. Deben confirmarse con el Product Owner y ajustarse al contrato real antes de aprobar el banco.

## Estado de completitud

| Elemento | Estado |
|---|---|
| Preparación (1.1 a 1.4) | Diligenciada de forma preliminar; PA-01 a PA-05 pendientes |
| Plan de pruebas (2.1) | Diligenciado preliminarmente |
| Matriz de trazabilidad (2.2) | 3 casos enlazados con 3 scripts; criterios provisionales |
| Datos (2.3) | 3 conjuntos ficticios ilustrativos en MD y CSV |
| Casos (2.4) | 3 casos creados |
| Scripts (2.5) | 3 scripts creados |
| Ambiente (2.6) | Requisitos documentados; ambiente no verificado |
| Revisión por pares (2.7) | Pendiente, no aprobada |
| Ejecución (3) | No ejecutado; no hay evidencias ni resultados reales |
| Evaluación (4) | Plantillas conservadas; informe indica 0 ejecutados y 3 no ejecutados |

## Organización

- `01_Preparacion/`: análisis, criterios, técnicas y escenarios.
- `02_Implementacion/`: plan, matriz, datos, casos, scripts, ambiente y revisión.
- `03_Ejecucion/`: preparación y registro; todos los casos siguen No ejecutado.
- `04_Evaluacion/`: gestión de incidencias, informe y mejora continua.
- `Sprint_1/`: estimación QA y sección propuesta para incorporar al acta de refinamiento.

## Identificadores

| Artefacto | Formato | Ejemplo |
|---|---|---|
| Escenario | `ESC-USR-CRE-NNN` | ESC-USR-CRE-001 |
| Caso | `USR-CRE-NNN` | USR-CRE-001 |
| Script | `SCR-USR-CRE-NNN` | SCR-USR-CRE-001 |
| Dato | `D-NNN` | D-001 |
| Pregunta abierta | `PA-NN` | PA-01 |

## Antes de aprobar o ejecutar

1. Obtener la HU oficial y el contrato del servicio.
2. Resolver PA-01 a PA-05 y ratificar/reemplazar los criterios propuestos.
3. Ajustar campos, datos, endpoint y respuestas esperadas.
4. Completar y cerrar la revisión por pares.
5. Verificar ambiente aislado y accesos; solo entonces ejecutar y registrar evidencias reales.

[Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md) · [Índice de casos](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md)

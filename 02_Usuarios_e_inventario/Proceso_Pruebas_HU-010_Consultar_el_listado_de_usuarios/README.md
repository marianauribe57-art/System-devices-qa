# Proceso de pruebas · HU-010 Consultar el listado de usuarios

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md) · [Índice de casos](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Matriz de trazabilidad](02_Implementacion/2.2_Matriz_de_trazabilidad.md)

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · Grupo 3 · Sprint 1 |
| Historia | HU-010 Consultar el listado de usuarios · RF-010 |
| Versión del banco | 1.0 (diseño) |
| Versión del producto | Por confirmar (no hay ambiente de ejecución en esta evidencia) |
| Responsable de elaboración | Mariana Uribe Muñoz (`marianauribe57-art`) · rama `qa/hu-010` · [issue #1](https://github.com/marianauribe57-art/System-devices-qa/issues/1) |
| Responsable de revisión | Designado por el Grupo 2 · pendiente |
| Última actualización | 28/11/2026 |
| Estado del artefacto | Borrador (para revisión por pares) |
| Estado de ejecución | No ejecutado |

## Organización del directorio

```text
Proceso_Pruebas_HU-010_Consultar_el_listado_de_usuarios/
├── README.md
├── 00_Flujo_metodologico.md
├── 00_Nomenclatura.md
├── 01_Preparacion/
│   ├── 1.1_Analisis_de_la_HU.md
│   ├── 1.2_Criterios_de_aceptacion.md
│   ├── 1.3_Tipos_y_tecnicas_de_prueba.md
│   └── 1.4_Escenarios_de_prueba.md
├── 02_Implementacion/
│   ├── 2.1_Plan_de_pruebas.md
│   ├── 2.2_Matriz_de_trazabilidad.md
│   ├── 2.3_Datos_de_prueba.md  (+ .csv)
│   ├── 2.4_Casos_de_prueba/      00_Indice_de_casos.md · USR-CONS-001 … 019
│   ├── 2.5_Scripts_de_prueba/    SCR-USR-CONS-001 … 019
│   ├── 2.6_Ambiente_de_pruebas.md
│   └── 2.7_Revision_por_pares.md
├── 03_Ejecucion/
│   ├── 3.1_Preparacion_de_la_ejecucion.md
│   └── 3.2_Registro_de_ejecucion.md
└── 04_Evaluacion/
    ├── 4.1_Gestion_de_incidencias.md
    ├── 4.2_Informe_de_resultados.md
    └── 4.3_Plan_de_mejora_continua.md
```

## Convención de identificadores

| Artefacto | Formato | Ejemplo con tu historia |
|---|---|---|
| Escenario | `ESC-MOD-FUN-NNN` | `ESC-USR-CONS-001` |
| Caso | `MOD-FUN-NNN` | `USR-CONS-001` |
| Script | `SCR-MOD-FUN-NNN` | `SCR-USR-CONS-001` |
| Dato | `D-NNN[A-D]` | `D-002A` |
| Incidencia | `INC-MOD-FUN-NNN` | `INC-USR-CONS-001` (solo si una corrida real falla) |

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).

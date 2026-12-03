# Estimación de QA · HU-010 Consultar el listado de usuarios

[Volver al índice](../README.md) · [Carpeta de la HU](../02_Usuarios_e_inventario/Proceso_Pruebas_HU-010_Consultar_el_listado_de_usuarios/)

| Campo | Valor |
|---|---|
| Responsable | Mariana Uribe Muñoz |
| Rama | `qa/hu-010` |
| Tamaño de la HU | 7 CA (CA-HU-010-01 a 07) · 6 RNF aplicables (001, 002, 004, 005, 006, 007) |
| Escenarios diseñados | 20 (1 básico · 9 alternos · 5 de excepción · 5 de calidad) · *la estimación inicial era 15; CA-06 pide 3 acciones y CA-04 pide pantalla, servicio y sesión cerrada* |
| Fuente | Ficha HU-010, páginas 20–21 del PDF de fichas |

## Estimación por tarea

| N.º | Tarea | Artefacto | Horas |
|---:|---|---|---:|
| 1 | Analizar la ficha, las dependencias y redactar las preguntas para el PO | 1.1 · Acta | 1,0 |
| 2 | Descomponer los 7 CA en Dado–Cuando–Entonces y los RNF en criterios verificables | 1.2 | 1,0 |
| 3 | Elegir tipos y técnicas y definir los escenarios | 1.3 · 1.4 | 1,5 |
| 4 | Redactar el plan de pruebas | 2.1 | 1,0 |
| 5 | Construir la matriz de trazabilidad | 2.2 | 1,0 |
| 6 | Preparar los datos ficticios (.md y .csv) | 2.3 | 1,0 |
| 7 | Redactar los casos y su índice (20 casos) | 2.4 | 3,0 |
| 8 | Redactar los scripts (20 scripts) | 2.5 | 3,5 |
| 9 | Definir el ambiente de pruebas | 2.6 | 0,5 |
| 10 | Abrir la PR y atender las observaciones del revisor (incluye la revisión previa del 29/11/2026: caso 020 y ajustes) | PR · 2.7 | 2,0 |
| | **Total** | | **15,5** |

> Estimación propia de la responsable, ajustada el 28/11/2026 al número real de escenarios y el 29/11/2026 por la revisión previa (inicial: 13,0 h). Se compara con su disponibilidad real en [Capacidad_QA.md](Capacidad_QA.md) durante el Sprint Planning.

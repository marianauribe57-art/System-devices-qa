# Estimación de QA · HU-013 Eliminar usuarios sin préstamos

[Volver al índice](../README.md) · [Carpeta de la HU](../02_Usuarios_e_inventario/Proceso_Pruebas_HU-013_Eliminar_usuarios_sin_prestamos/)

| Campo | Valor |
|---|---|
| Responsable | Ismael Mira Correa |
| Rama | `qa/hu-013` |
| Tamaño de la HU | 4 CA (CA-HU-013-01 a 04) · 4 reglas (19 a 22, RN-006) · 2 RNF aplicables (003, 008) |
| Escenarios diseñados | 14 (1 básico · 5 alternos · 3 de excepción · 5 de calidad y restricciones) |
| Fuente | Ficha HU-013, páginas 26–27 del PDF de fichas |

## Estimación por tarea

| N.º | Tarea | Artefacto | Horas |
|---:|---|---|---:|
| 1 | Analizar la ficha, las dependencias y redactar las preguntas para el PO | 1.1 · Acta | 1,0 |
| 2 | Descomponer los 4 CA en Dado–Cuando–Entonces y las reglas y RNF en criterios verificables | 1.2 | 0,5 |
| 3 | Elegir tipos y técnicas y definir los escenarios | 1.3 · 1.4 | 1,0 |
| 4 | Redactar el plan de pruebas | 2.1 | 1,0 |
| 5 | Construir la matriz de trazabilidad | 2.2 | 0,5 |
| 6 | Preparar los datos ficticios: usuarios, equipos y préstamos (.md y .csv) | 2.3 | 1,0 |
| 7 | Redactar los casos y su índice (14 casos) | 2.4 | 2,0 |
| 8 | Redactar los scripts (14 scripts) | 2.5 | 2,5 |
| 9 | Definir el ambiente de pruebas | 2.6 | 0,5 |
| 10 | Abrir la PR y atender las observaciones del revisor | PR · 2.7 | 1,5 |
| | **Total** | | **11,5** |

> Estimación propia del responsable. Se compara con su disponibilidad real en [Capacidad_QA.md](Capacidad_QA.md) durante el Sprint Planning; las horas se le envían al líder para que las registre.

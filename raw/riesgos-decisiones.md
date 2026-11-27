---
titulo: Registro de riesgos y decisiones
version: 0.1
estado: borrador
dueno: Tú
fecha_creacion: 2026-11-24
proxima_revision: al aparecer un riesgo o decisión nueva
tipo: registro
reutilizable: true
---

# 04 — Registro de riesgos y decisiones

## Cómo se usa este documento *(método)*
- Cada riesgo tiene ID, descripción, probabilidad, impacto, mitigación y dueño.
- Cada decisión tiene ID, fecha, contexto, opciones consideradas, decisión tomada y responsable.
- Escala: probabilidad e impacto en **Alta / Media / Baja**.
- Un riesgo se cierra cuando deja de aplicar o se convierte en decisión.

## Registro de riesgos *(caso)*

| ID | Riesgo | Prob. | Impacto | Mitigación | Dueño |
|---|---|---|---|---|---|
| R1 | Baja disponibilidad de la pareja (≈6 h/semana, a confirmar) retrasa fases que dependen de ellos | Alta | Alto | Concentrar su tiempo en Fase 2; reducir alcance del MVP; usar sesiones cortas y grabadas | Tú |
| R2 | El embarazo (mes 4) reduce aún más su disponibilidad antes de la semana 12 | Media | Alto | Hito duro en semana 12; nada crítico después; plan B con material ya grabado | Tú |
| R3 | Presupuesto incierto o insuficiente para servicios externos | Media | Medio | Arrancar con herramientas gratuitas; gasto solo en dominio/hosting; decidir tras Fase 0 | Ambos |
| R4 | Exposición de la historia migratoria de forma que incomode o exotice | Media | Alto | Límites narrativos acordados en Fase 0; revisión de todo contenido por ellos antes de publicar | Ellos |
| R5 | La pareja no siente el proyecto como suyo y se desentiende | Media | Alto | Gobierno claro (ellos deciden contenido); [[acuerdos-con-artista]] firmado; victorias tempranas | Tú |
| R6 | Dependencia de plataformas (redes que cambian reglas o limitan alcance) | Media | Medio | Lista de correo propia desde el MVP; contenido reutilizable en varios canales | Tú |
| R7 | Sobrecarga de trabajo para ti (20 h/semana) y burnout | Media | Medio | WBS realista; priorizar MVP; revisar carga semanalmente | Tú |
| R8 | El proyecto no genera ingresos en 3 meses y se percibe como fracaso | Media | Medio | Definir éxito como validación de demanda, no solo ingreso; comunicarlo desde el inicio | Ambos |
| R9 | Choque de expectativas sobre el alcance ("plataforma" vs. "presencia mínima") | Alta | Medio | Acordar alcance del MVP por escrito en Fase 0 | Ambos |
| R10 | Falta de material audiovisual de calidad para lanzar | Media | Medio | Inventario de activos en Fase 0; grabar en Fase 2 con lo disponible | Tú |

## Registro de decisiones *(caso)*

| ID | Fecha | Decisión | Contexto | Responsable |
|---|---|---|---|---|
| D1 | 2026-11-24 | Horizonte de 3 meses para todo lo que requiera a la pareja | Embarazo en mes 4 | Tú |
| D2 | 2026-11-24 | MVP mínimo y rápido | Baja percepción de necesidad por parte de ellos | Tú |
| D3 | 2026-11-24 | Gobierno: tú técnica, ellos contenido y límites | Objetivo de apropiación | Ambos |
| D4 | 2026-11-24 | Expediente de 6 documentos, no un único documento | Evitar documento único largo | Tú |
| D5 | 2026-11-24 | Presupuesto aparcado hasta nueva indicación | Indicación del usuario | Tú |
| D6 | 2026-11-24 | Formato Markdown con frontmatter y enlaces Obsidian | Seguimiento en Obsidian | Tú |

## Decisiones pendientes *(caso)*
- [ ] Confirmar dedicación real de la pareja.
- [ ] Confirmar presupuesto y quién cubre gastos.
- [ ] Definir límites narrativos (qué se cuenta y qué no).
- [ ] Validar alcance del MVP con el dúo.
- [ ] Validar estructura de documentos con ellos.

## Riesgos que requieren acción antes de la reunión de Fase 0 *(caso)*
1. **R4** y **R9**: preparar borrador de límites narrativos y de alcance del MVP para discutir.
2. **R1**: pedir a la pareja una estimación realista de horas.
3. **R3**: llevar una horquilla de presupuesto orientativa (no vinculante).
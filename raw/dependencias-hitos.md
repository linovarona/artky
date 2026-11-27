---
titulo: Dependencias e hitos
version: 0.1
estado: borrador
dueno: Tú
fecha_creacion: 2026-11-24
proxima_revision: semanal
tipo: dependencias
reutilizable: true
---

# 03 — Dependencias e hitos

## Cómo se usa este documento *(método)*
- Traduce el [[wbs-workstreams]] a una **secuencia temporal** con fechas ancla.
- Cada hito tiene criterio de cierre verificable (no "terminado", sino "cómo se sabe que está terminado").
- Las dependencias se leen como "X no puede empezar hasta que Y esté cerrado".
- Escala de holgura: **Crítica** (sin margen), **Ajustada** (poco margen), **Holgada** (margen amplio).
- Los riesgos remiten a [[riesgos-decisiones]].

## Calendario de hitos *(caso)*

Semana 0 = inicio del proyecto (2026-11-24). Hito duro en semana 12.

| Hito | Semana | Fecha estimada | Criterio de cierre | Holgura | Riesgos |
|---|---|---|---|---|---|
| H0 — Expediente y plan listos | 0 | 2026-11-24 | Docs 00–04 en borrador | Holgada | R7 |
| H1 — Acuerdos cerrados ⭐ | 2 | 2026-12-08 | [[acuerdos-con-artista]] validado por el dúo | Crítica | R5, R9 |
| H2 — Límites narrativos definidos ⭐ | 2 | 2026-12-08 | Documento de límites aprobado por el dúo | Crítica | R4 |
| H3 — Identidad definida ⭐ | 5 | 2026-12-29 | Brief de marca y guion narrativo aprobados | Ajustada | R4, R9 |
| H4 — Activos base listos ⭐ | 8 | 2027-01-19 | Material suficiente para lanzar (grabaciones, fotos, textos) | Crítica | R1, R2, R10 |
| H5 — MVP publicado ⭐ | 10 | 2027-02-02 | Landing accesible + canales activos + lista de correo | Ajustada | R3, R6, R7 |
| H6 — Primera validación ⭐ | 12 | 2027-02-16 | Primer ingreso o evidencia de demanda | Crítica | R8 |
| **Hito duro** | **12** | **2027-02-16** | **Todo lo que requiere al dúo, cerrado** | **Crítica** | **R1, R2** |
| H7 — Traspaso completado | 12 | 2027-02-16 | Manual operativo + plan de continuidad | Ajustada | R5 |

## Grafo de dependencias *(caso)*

Lectura: `A → B` significa "B no empieza hasta que A esté cerrado".


H0 → H1 → H2 → H3 → H4 → H5 → H6 → H7
                ↑         ↑
                └─ WS1-T5 ┘   (identidad visual alimenta el MVP)

Dependencias detalladas por hito:

| Hito | Depende de (tareas) | Bloquea a |
|---|---|---|
| H1 | WS5-T1, WS5-T2 | Todo el proyecto |
| H2 | WS1-T3, WS6-T3 | WS1-T4, WS2-T5, WS2-T6 |
| H3 | WS1-T2, WS1-T4, WS1-T5, WS1-T6, WS1-T7 | WS2-T2, WS2-T3, WS3-T2 |
| H4 | WS2-T1, WS2-T2, WS2-T3, WS2-T4, WS2-T6 | WS3-T6, WS4-T2 |
| H5 | WS3-T1, WS3-T2, WS3-T3, WS3-T4, WS3-T5, WS3-T6, WS3-T7 | WS4-T1, WS4-T2, WS5-T5 |
| H6 | WS4-T1, WS4-T2, WS4-T3, WS4-T4 | WS5-T6 |
| H7 | WS5-T5, WS5-T6 | — |

## Ruta crítica *(caso)*

Secuencia que determina la fecha del hito duro. Cualquier retraso aquí retrasa el proyecto entero:


H1 → H2 → H3 → H4 → H5 → H6 → Hito duro


Tareas en la ruta crítica:

| Orden | Tarea | Workstream | Holgura |
|---|---|---|---|
| 1 | WS5-T2 (firmar acuerdos) | WS-5 | Crítica |
| 2 | WS1-T3 (límites narrativos) | WS-1 | Crítica |
| 3 | WS1-T7 (validar identidad) | WS-1 | Ajustada |
| 4 | WS2-T2 (grabación base) | WS-2 | Crítica |
| 5 | WS2-T6 (aprobar contenido) | WS-2 | Crítica |
| 6 | WS3-T6 (publicar MVP) | WS-3 | Ajustada |
| 7 | WS4-T3 (validar demanda) | WS-4 | Crítica |

## Tareas con holgura (pueden deslizarse) *(caso)*

Si el dúo tiene una semana de baja disponibilidad, estas tareas pueden moverse sin afectar al hito duro:

| Tarea | Workstream | Holgura |
|---|---|---|
| WS1-T5 (identidad visual) | WS-1 | Ajustada |
| WS2-T3 (fotos) | WS-2 | Holgada |
| WS2-T4 (calendario editorial) | WS-2 | Holgada |
| WS3-T1 (stack) | WS-3 | Holgada |
| WS3-T7 (analítica) | WS-3 | Holgada |
| WS6-T2 (licencias) | WS-6 | Holgada |
| WS6-T4 (privacidad) | WS-6 | Holgada |

## Puntos de control semanales *(método)*

| Semana | Qué se revisa | Quién |
|---|---|---|
| 1 | H1/H2 en riesgo; disponibilidad real del dúo | Tú + Dúo |
| 2 | Cierre H1/H2; arranque Fase 1 | Tú + Dúo |
| 4 | Avance H3; inventario de activos | Tú |
| 5 | Cierre H3; arranque Fase 2 | Tú + Dúo |
| 8 | Cierre H4; arranque Fase 3 | Tú + Dúo |
| 10 | Cierre H5; arranque Fase 4 | Tú |
| 12 | Cierre H6/H7; hito duro | Ambos |

## Escenarios de desviación *(caso)*

| Escenario | Probabilidad | Impacto en hitos | Plan de contingencia |
|---|---|---|---|
| El dúo no confirma dedicación en semana 1 | Media | H1 se retrasa → todo desliza | Fijar dedicación mínima por escrito en H1; si no, reducir alcance del MVP |
| La grabación base (WS2-T2) se retrasa | Media | H4 y H5 deslizan | Usar material existente del inventario (WS2-T1); grabar en dos sesiones cortas |
| El MVP no está listo en semana 10 | Baja | H6 en riesgo | Publicar versión mínima (landing + correo) y posponer servicio |
| No hay ingreso en semana 12 | Media | H6 se redefine | Aceptar "evidencia de demanda" como cierre válido (ver R8) |

## Alertas tempranas *(método)*
- Si en **semana 2** no hay H1 cerrado → activar contingencia de alcance.
- Si en **semana 5** no hay H3 cerrado → recortar WS2-T3 y WS2-T4.
- Si en **semana 8** no hay H4 cerrado → usar material existente y no grabar más.
- Si en **semana 10** no hay H5 → publicar MVP mínimo.


---

## Notas

- **Hito duro en semana 12** coincide con H6 y H7: es intencional. Todo lo que requiere al dúo debe cerrarse ahí.
- **Ruta crítica** = 7 tareas. Es tu lista de vigilancia semanal; si una se mueve, avisas.
- **Escenarios de desviación** convierten el registro de riesgos en planes concretos, no en advertencias genéricas.
- **Alertas tempranas** son el mecanismo de control: si se dispara una, ya sabes qué recortar.

---

## Estado del expediente

| # | Documento | Estado |
|---|---|---|
| 00 | README | ✅ borrador |
| 01 | Roadmap | ✅ borrador |
| 02 | WBS | ✅ borrador |
| 03 | Dependencias e hitos | ✅ borrador |
| 04 | Riesgos y decisiones | ✅ borrador |
| 05 | Acuerdos con la artista | ⬜ pendiente (al final) |

Solo queda el **05 (acuerdos con la artista)**, que dejamos para el final como pediste. Cuando quieras lo redacto, o si prefieres revisar/ajustar alguno de los cinco anteriores antes, dime cuál.
---
titulo: WBS por workstreams
version: 0.1
estado: borrador
dueno: Tú
fecha_creacion: 2026-11-24
proxima_revision: semanal
tipo: wbs
reutilizable: true
---

# 02 — WBS por workstreams

## Cómo se usa este documento *(método)*
- El proyecto se divide en **frentes paralelos (workstreams)** que avanzan a distinto ritmo.
- Cada tarea tiene ID (WS-Tn), fase del [[roadmap-fases]], dueño, dependencias y riesgo asociado.
- Convención: **Tú** = desarrollador; **Dúo** = la pareja; **Ambos** = decisión conjunta.
- Las tareas marcadas con ⭐ son críticas para el hito duro de semana 12.
- Los riesgos remiten a [[riesgos-decisiones]].

## Vista general de workstreams *(método)*
| WS | Frente | Foco | Dueño principal | Fases |
|---|---|---|---|---|
| WS-1 | Marca e identidad | Quién es el dúo y cómo se presenta | Dúo + Tú | 0–1 |
| WS-2 | Contenido y activos | Material y calendario editorial | Dúo | 1–2 |
| WS-3 | Producto y plataforma | Web, canales, servicios | Tú | 2–3 |
| WS-4 | Comunidad y monetización | Audiencia, oferta, ingresos | Ambos | 3–4 |
| WS-5 | Operaciones y gobierno | Acuerdos, seguimiento, traspaso | Tú | 0–5 |
| WS-6 | Legal y privacidad | Derechos, licencias, datos | Tú + Dúo | 0–3 |

---

## WS-1 — Marca e identidad *(caso)*
| ID | Tarea | Fase | Dueño | Depende de | Riesgo |
|---|---|---|---|---|---|
| WS1-T1 | Reunión inicial y acuerdos | 0 | Ambos | — | R5, R9 |
| WS1-T2 | Definir posicionamiento del dúo | 1 | Dúo | WS1-T1 | R4 |
| WS1-T3 | Acordar tono y límites narrativos ⭐ | 1 | Dúo | WS1-T1 | R4 |
| WS1-T4 | Guion narrativo de la historia | 1 | Tú + Dúo | WS1-T3 | R4 |
| WS1-T5 | Identidad visual mínima (logo, paleta, tipografía) | 1 | Tú | WS1-T2 | — |
| WS1-T6 | Mensajes clave y bio del dúo | 1 | Ambos | WS1-T2 | — |
| WS1-T7 | Validación de identidad por el dúo ⭐ | 1 | Dúo | WS1-T4, WS1-T5 | R9 |

## WS-2 — Contenido y activos *(caso)*
|   ID   | Tarea                                                         | Fase | Dueño    | Depende de | Riesgo |
| :----: | ------------------------------------------------------------- | ---- | -------- | ---------- | ------ |
| WS2-T1 | Inventario de activos existentes (fotos, vídeos, grabaciones) | 0    | Tú + Dúo | WS1-T1     | R10    |
| WS2-T2 | Grabación de material base ⭐                                  | 2    | Dúo + Tú | WS1-T7     | R1, R2 |
| WS2-T3 | Fotos y material para redes                                   | 2    | Dúo      | WS1-T7     | R10    |
| WS2-T4 | Calendario editorial mínimo                                   | 2    | Tú       | WS1-T6     | R1     |
| WS2-T5 | Primeras piezas de contenido (borradores)                     | 2    | Tú + Dúo | WS2-T4     | R4     |
| WS2-T6 | Revisión y aprobación de contenido por el dúo ⭐               | 2    | Dúo      | WS2-T5     | R4     |

## WS-3 — Producto y plataforma *(caso)*
| ID     | Tarea                                | Fase | Dueño | Depende de     | Riesgo |
| ------ | ------------------------------------ | ---- | ----- | -------------- | ------ |
| WS3-T1 | Decidir stack y herramientas del MVP | 2    | Tú    | WS1-T1         | R3     |
| WS3-T2 | Landing/web del dúo                  | 3    | Tú    | WS1-T7, WS3-T1 | —      |
| WS3-T3 | Configurar canales (redes, correo)   | 3    | Tú    | WS1-T6         | R6     |
| WS3-T4 | Lista de correo propia ⭐             | 3    | Tú    | WS3-T3         | R6     |
| WS3-T5 | Primer servicio/producto mínimo      | 3    | Ambos | WS1-T2         | R9     |
| WS3-T6 | Publicación del MVP ⭐                | 3    | Tú    | WS3-T2, WS3-T3 | R7     |
| WS3-T7 | Analítica básica                     | 3    | Tú    | WS3-T6         | —      |

## WS-4 — Comunidad y monetización *(caso)*
| ID | Tarea | Fase | Dueño | Depende de | Riesgo |
|---|---|---|---|---|---|
| WS4-T1 | Definir oferta inicial a la comunidad | 3 | Ambos | WS3-T5 | R9 |
| WS4-T2 | Primeras acciones de comunidad | 4 | Ambos | WS3-T6 | R6 |
| WS4-T3 | Medir respuesta y validar demanda ⭐ | 4 | Tú | WS4-T2 | R8 |
| WS4-T4 | Primer ingreso o evidencia de demanda ⭐ | 4 | Ambos | WS4-T3 | R8 |

## WS-5 — Operaciones y gobierno *(caso)*
| ID | Tarea | Fase | Dueño | Depende de | Riesgo |
|---|---|---|---|---|---|
| WS5-T1 | Redactar [[acuerdos-con-artista]] | 0 | Tú | — | R5 |
| WS5-T2 | Firmar/validar acuerdos con el dúo ⭐ | 0 | Ambos | WS5-T1 | R5, R9 |
| WS5-T3 | Mantener [[README-expediente]] actualizado | 0–5 | Tú | — | R7 |
| WS5-T4 | Seguimiento semanal de carga y avance | 1–5 | Tú | — | R7 |
| WS5-T5 | Manual operativo para el dúo ⭐ | 5 | Tú | WS3-T6 | R5 |
| WS5-T6 | Plan de continuidad post-embarazo ⭐ | 5 | Ambos | WS5-T5 | R2 |

## WS-6 — Legal y privacidad *(caso)*
| ID | Tarea | Fase | Dueño | Depende de | Riesgo |
|---|---|---|---|---|---|
| WS6-T1 | Derechos de uso de grabaciones y backing tracks | 0 | Tú + Dúo | WS1-T1 | R4 |
| WS6-T2 | Licencias de música e imágenes | 1 | Tú | WS6-T1 | — |
| WS6-T3 | Consentimiento para contar la historia ⭐ | 0 | Dúo | WS1-T1 | R4 |
| WS6-T4 | Aviso de privacidad y tratamiento de datos (correo) | 3 | Tú | WS3-T4 | — |

---

## Ruta crítica al hito duro (semana 12) *(caso)*
Secuencia mínima que no puede fallar:

```
WS1-T1 → WS1-T3 ⭐ → WS1-T7 ⭐ → WS2-T2 ⭐ → WS2-T6 ⭐
→ WS3-T6 ⭐ → WS4-T3 ⭐ → WS5-T5 ⭐
```

Si alguna de estas se retrasa, el hito duro peligra. El resto puede deslizarse o recortarse.

## Tareas que NO requieren al dúo *(caso)*
Pueden ejecutarse aunque su disponibilidad caiga (R1, R2):
- WS3-T1, WS3-T2, WS3-T3, WS3-T4, WS3-T7
- WS5-T3, WS5-T4
- WS6-T2, WS6-T4

## Resumen de carga *(caso)*
| Dueño | Nº tareas | Tareas ⭐ |
|---|---|---|
| Tú | 24 | 9 |
| Dúo | 18 | 10 |
| Ambos | 11 | 6 |

> **Nota**: el dúo concentra las tareas críticas ⭐. Eso confirma el riesgo R1/R2: su tiempo es el recurso escaso. El WBS está diseñado para que, si su disponibilidad cae, las tareas no críticas se recorten primero.

## Tareas fuera de alcance *(método)*
- Campaña de pago, app móvil, producción audiovisual profesional, expansión geográfica (ver [[roadmap-fases]]).


---

## Notas

- **Ruta crítica**: es lo más valioso del documento. Si tienes que recortar, recortas lo que no esté ahí.
- **Separación "requiere al dúo" / "no requiere"**: te permite seguir avanzando en semanas de baja disponibilidad.
- **Trazabilidad**: cada tarea remite a fase y riesgo, así que el WBS, el roadmap y el registro de riesgos quedan conectados sin duplicar información.

---

## Estado del expediente

| # | Documento | Estado |
|---|---|---|
| 00 | README | ✅ borrador |
| 01 | Roadmap | ✅ borrador |
| 02 | WBS | ✅ borrador |
| 03 | Dependencias e hitos | ⬜ pendiente |
| 04 | Riesgos y decisiones | ✅ borrador |
| 05 | Acuerdos con la artista | ⬜ pendiente (al final, como pediste) |

Quedan **03** y **05**. El 03 (dependencias e hitos) es corto y complementa al WBS; el 05 lo dejamos para el final. ¿Redacto el **03** ahora?
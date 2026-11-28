---
nombre: método de documentación
estado: borrador
dueño: tú
última_actualización: 2026-11-27
---

# 06 — Método de documentación y supervisión

> **Nota para agentes:** esta es la nota más importante del expediente. Léela antes de hacer cualquier tarea.

---

## La misión del vault

El vault de ARTKY no es solo una organización de notas. Es **evidencia auditable** de que un servicio real se prestó.

Si no se documenta, no hay servicio. Si no hay servicio, hay donación. Si hay donación, hay impuestos.

**El vault es la defensa legal del proyecto.**

---

## El ciclo de documentación

Cada fase tiene un ciclo que se debe cerrar:

```
1. GENERAR
   → Crear el entregable en `entregables/fX/`

2. ENVIAR
   → Enviar el entregable por email al cliente

3. CONFIRMAR
   → Recibir la confirmación por email del cliente

4. GUARDAR
   → Guardar la confirmación en `notas/` o `entregables/fX/`
```

**Ninguna fase se considera completa hasta que el ciclo está cerrado.**

---

## Cómo supervisar

El agente revisa en cada fase:

| Paso | ¿Está hecho? | Dónde se ve |
|---|---|---|
| Generar | ✅ / ❌ | `entregables/fX/` |
| Enviar | ✅ / ❌ | Constancia en la fase |
| Confirmar | ✅ / ❌ | Respuesta del cliente |
| Guardar | ✅ / ❌ | `notas/` o `entregables/fX/` |

Si algún paso falta, la fase está incompleta.

---

## Cómo hacer cumplir

1. **No avanzar de fase** hasta que el ciclo está completo.
2. **Recordar al cliente** si no confirma.
3. **Actualizar el expediente** según avance el proyecto.
4. **Documentar cada decisión** en `decisiones/`.
5. **Documentar cada riesgo** en `riesgos/`.

---

## Estructura de carpetas

| Carpeta | Para qué sirve |
|---|---|
| `expediente/` | Gestión interna del proyecto |
| `entregables/` | Documentación para el cliente, por fase |
| `notas/` | Capturas, confirmaciones, evidencia |
| `decisiones/` | Decisiones puntuales |
| `riesgos/` | Riesgos activos |
| `acuerdos/` | Acuerdos de trabajo |

---

## Referencias

- [[01-roadmap]] — Roadmap por fases
- [[02-wbs]] — WBS y workstreams
- [[03-dependencias]] — Dependencias e hitos
- [[04-riesgos]] — Riesgos y decisiones
- [[05-acuerdos]] — Acuerdos con la artista
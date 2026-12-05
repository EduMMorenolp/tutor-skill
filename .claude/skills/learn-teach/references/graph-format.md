# Formato del grafo de conocimiento

**Qué es:** las proposiciones que el learner **sostiene** (las acepta como obviamente ciertas) y las cadenas de razonamiento que las sostienen entre sí. Vive en `knowledge/graph.md` en la raíz del workspace.

- **Se lee** al inicio de cada sesión: es la base de lo que ya se sostiene — de ahí sale la poda del plan. Nada en el grafo se reenseña.
- **Se escribe** al consolidar (fase 5 de la sesión).

## Qué SÍ va al grafo

- Proposiciones verificadas: las que aterrizaron en un check aprobado durante la enseñanza, o que el learner ya sostenía y son relevantes para futuras sesiones.
- Cadenas: conclusiones con sus premisas (referenciando ids de proposiciones).

## Qué NO va

- Calificaciones, niveles de confianza, rankings de habilidad → eso es evidencia de sesión, vive en `knowledge/sessions/`.
- Planes de lección, estructura de la sesión, material de práctica.
- Cosas "vistas" pero no sostenidas: una explicación que el learner leyó no es una proposición sostenida.
- Conjeturas del propio agente sin verificación del learner.

## Esquema

```markdown
## Proposiciones

### P7: <afirmación corta y autocontenida, una sola idea>
- **Estado:** sostenida
- **Origen:** [sesión 2026-12-02-…](sessions/…) · 2026-12-02
- **Refuerzos:** práctica 2026-12-05 (resuelto solo)   <!-- opcional -->
- **Notas:** <!-- matiz, condiciones de validez, relación con otras P -->

## Cadenas

### C3: <conclusión>
- **Premisas:** P2, P7, P11
- **Origen:** [sesión …](sessions/…) · 2026-12-02
```

## Reglas de escritura (consolidación)

1. **Ids estables:** `P#` / `C#`; siguiente número = max existente + 1. Nunca reutilizar un id borrado.
2. **Antes de crear, buscar equivalente.** Si ya existe la misma proposición → **actualizar** la existente (añadir origen/refuerzo, matiz si hace falta), no duplicar. Si dos entradas resultaron ser la misma → fusionar y re-apuntar las cadenas que las referencien.
3. **Cadenas referencian ids**, no texto. Si una premisa se fusiona, actualizar la referencia.
4. **Proposición = una idea.** Si al escribirla necesitas "y además…", son dos proposiciones.
5. **Un solo estado: "sostenida".** El grafo no lleva estados de progreso — lo que está, está sostenido. Lo parcial vive en la sesión.
6. **Proveniencia siempre:** cada entrada nueva lleva link de sesión y fecha. Sin proveniencia, no entra.
7. Se puede **simplificar** cadenas redundantes al leer (si C5 es la única premisa de C9 y C9 solo re-expresa C5, fusionar), pero no reescribir entradas ajenas sin motivo.

## Lectura al inicio de sesión

- Extraer la lista de proposiciones sostenidas: es lo que NO se vuelve a enseñar y de dónde se ancla cada plan.
- Las cadenas muestran cómo llegaron las cosas a sostenerse: úsalas para derivar lo nuevo desde lo sostenido en vez de repetir explicaciones pasadas.
- El grafo **no** es un curriculum ni un syllabus: es hechos sostenidos y sus conexiones. El orden lo pone el plan de la sesión, no el grafo.

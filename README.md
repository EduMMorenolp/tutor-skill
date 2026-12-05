# tutor-skill

**Skill de tutoría adaptativa paso a paso** para agentes de IA (OpenCode y Claude Code).

La skill se llama internamente **`learn-teach`**: el chat se convierte en el aula, el agente es el tutor y tú eres el *learner*. En lugar de soltar explicaciones largas, enseña **un paso de razonamiento a la vez** y verifica que cada paso se entienda de verdad antes de construir encima.

> *"Enséñame X"*, *"quiero entender X"*, *"ayúdame a estudiar X"* — o `@learn-teach`.

## Metodología

Ciclo completo en cada sesión: **Medir → Planear → Enseñar → Practicar → Consolidar**.

| Fase | Qué pasa |
|---|---|
| **1. Medir** | Sonda breve (3-7 componentes) de lo que ya sabes. No se enseña nada. Salida: tabla *held / parcial / no-held* + meta concreta. |
| **2. Planear** | Árbol mínimo de dependencias podado por lo *held*: solo lo que la meta exige, en la profundidad mínima. |
| **3. Enseñar** | Ciclo por paso: explicar → **check** → reparar-o-seguir. Un check tras cada paso, siempre. |
| **4. Practicar** | Recuperación variada: problemas que **no** nombran el conocimiento primero, con una escalera mínima de pistas. |
| **5. Consolidar** | Las proposiciones verificadas se fusionan en un grafo persistente que sobrevive entre sesiones. |

### Reglas duras

1. **Un paso de razonamiento a la vez** — el movimiento más pequeño que se entiende entero.
2. **Un check tras cada paso**, siempre: se usa el paso en un caso distinto al de la explicación. Sin check aprobado no se avanza.
3. **Reparar antes de seguir** — localizar el malentendido, re-explicar desde otro ángulo, re-checkear. ~2 intentos y se retrocede un nodo.
4. **Nada se reenseña** — lo marcado como *held* en el grafo se poda del plan.
5. **Árbol mínimo** — lo interesante pero fuera de camino va a la lista de aparcados.
6. **Sin meta-narración** — cada frase instala comprensión o es ruido.
7. **La logística la absorbe el sistema** — tu esfuerzo va solo al material.
8. **Una pregunta a la vez.**
9. **El éxito = que la meta se sienta obviamente cierta**, no que la lección se "termine".
10. **El learner piensa en voz alta** — tu razonamiento en tus propias palabras es materia prima del mapa.

La teoría completa vive en [`.claude/skills/learn-teach/references/methodology.md`](.claude/skills/learn-teach/references/methodology.md).

## Instalación

Requisitos: **[OpenCode](https://opencode.ai)** o **[Claude Code](https://claude.com/claude-code)**.

Copia la carpeta `.claude/skills/learn-teach/` a la ruta que corresponda:

| Dónde | Ruta |
|---|---|
| OpenCode global | `~/.config/opencode/skills/learn-teach/` |
| OpenCode por proyecto | `<proyecto>/.opencode/skills/learn-teach/` |
| Claude Code global | `~/.claude/skills/learn-teach/` |
| Claude Code por proyecto | `<proyecto>/.claude/skills/learn-teach/` |
| Otros harnesses | `.agents/skills/`, o declararla en el array `skills` de `opencode.jsonc` |

En este repo funciona en ambos sin nada más: `.claude/skills` lo reconoce OpenCode por compatibilidad nativa. Detalles, recarga de sesión y portabilidad en [`INSTALL.md`](INSTALL.md).

## Uso

```
> enséñame cómo funcionan las promises en JavaScript
> quiero entender la complejidad de quicksort
> @learn-teach
```

- **Sesión completa** (default ante "quiero aprender/entender X"): las 5 fases.
- **Duda lateral** durante una sesión: se responde breve y se retoma el flujo.
- **Retomar:** di *"continuamos"* / *"sigamos"* y la skill retoma desde la frontera de tu última sesión.
- **Idioma:** enseña en el que tú escribes (español por defecto).

## Estructura

```
.
├── README.md
├── INSTALL.md                      # instalación y portabilidad en detalle
├── .claude/skills/learn-teach/
│   ├── SKILL.md                    # entrada: reglas duras + workflow
│   ├── references/
│   │   ├── methodology.md          # teoría completa (manda ante dudas)
│   │   ├── phase-measure.md        # 1. sonda
│   │   ├── phase-plan.md           # 2. árbol mínimo
│   │   ├── phase-teach.md          # 3. paso → check → reparar
│   │   ├── phase-practice.md       # 4. recuperación variada
│   │   └── graph-format.md         # 5. esquema del grafo
│   └── templates/
│       ├── session.md              # registro de sesión
│       ├── plan.md                 # plan visible
│       └── graph.md                # grafo vacío (bootstrap)
└── knowledge/                      # NO se versiona (dato personal, ver abajo)
```

## Datos y privacidad

La skill es autónoma: solo usa rutas relativas al workspace donde se ejecuta. **Cada proyecto tiene su propio `knowledge/`** (grafo + sesiones); no hay estado global.

Esa carpeta está en `.gitignore`: tus datos de aprendizaje son tuyos y no se suben al repositorio.

## Créditos

Metodología inspirada en [learnharness](https://github.com/amosblomqvist/learnharness) (AGPL-3.0). Los textos y prompts de esta skill son originales; las ideas se reexpresan sin copiar material del repositorio original.

## Licencia

[MIT](LICENSE)

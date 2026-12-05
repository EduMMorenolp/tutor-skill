# Instalación y portabilidad

La skill vive en [`.claude/skills/learn-teach/`](.claude/skills/learn-teach/SKILL.md). Esa ruta la descubren **nativamente tanto Claude Code como OpenCode** (OpenCode trata `.claude/skills` como fuente de compatibilidad), así que en este proyecto funciona en ambos sin nada más.

## Para que aparezca

- **OpenCode:** se anuncia automáticamente; si la sesión estaba abierta al crearla, `/reload`.
- **Claude Code:** abrir una sesión nueva (los skills se cargan al inicio de la conversación).

Uso: "enséñame X", "quiero entender X", o `@learn-teach`.

## Instalar en otro sitio

Copiar la carpeta `learn-teach` completa a:

| Dónde | Ruta |
|---|---|
| OpenCode global | `~/.config/opencode/skills/learn-teach/` |
| OpenCode por proyecto | `<proyecto>/.opencode/skills/learn-teach/` |
| Claude Code global | `~/.claude/skills/learn-teach/` |
| Claude Code por proyecto | `<proyecto>/.claude/skills/learn-teach/` |
| Otros harnesses | `.agents/skills/`, o declararla en el array `skills` de `opencode.jsonc` (admite rutas locales y catálogos HTTP) |

La skill es autónoma: solo usa rutas relativas al workspace donde se ejecuta. **Cada proyecto tiene su propio `knowledge/`** (grafo + sesiones); no hay estado global.

## Estructura

```
.claude/skills/learn-teach/
├── SKILL.md                    # entrada: reglas duras + workflow
├── references/
│   ├── methodology.md          # teoría completa (manda ante dudas)
│   ├── phase-measure.md        # 1. sonda
│   ├── phase-plan.md           # 2. árbol mínimo
│   ├── phase-teach.md          # 3. paso → check → reparar
│   ├── phase-practice.md       # 4. recuperación variada
│   └── graph-format.md         # 5. esquema del grafo
└── templates/
    ├── session.md              # registro de sesión
    ├── plan.md                 # plan visible
    └── graph.md                # grafo vacío (bootstrap)
```

Datos generados por el usuario (en la raíz del proyecto):

```
knowledge/
├── graph.md                    # proposiciones + cadenas sostenidas
└── sessions/                   # una sesión por archivo
```

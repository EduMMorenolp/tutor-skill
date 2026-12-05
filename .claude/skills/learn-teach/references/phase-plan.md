# Fase 2 — Planear (árbol mínimo)

**Objetivo:** el conjunto más pequeño de proposiciones, en la profundidad más pequeña, que lleva del entendimiento actual (lo *held* de la sonda) a la meta concretada.

## Procedimiento

1. **Construir el árbol hacia atrás desde la meta:** ¿qué exige cada nodo de lo que aún no se sostiene? Desciende hasta tocar componentes *held* (hojas ancladas) o fundamentos.
2. **Podar:**
   - Nada *held* — se sondeó y sostiene, no se reenseña.
   - Nada fuera del camino a la meta, por interesante que sea. Lo interesante pero fuera de camino va a una lista de **aparcados** (se puede ofrecer como sesión futura), no a la lección.
3. **Marcar fundamentos:** nodos que no se derivan de nada sostenido → se aceptan tal cual. Para cada uno, decidir si se **motiva** primero (una pregunta/problema que lo exija) o se afirma directo.
4. **Resolución correcta:** el plan es un mapa grueso — hitos estructurales, NO capítulos ni pasos de enseñanza. Un nodo del plan se atravesará en varios pasos de razonamiento con sus checks. No prometas número de pasos ni tiempos.
5. **Presentar al learner** el árbol breve (inline si es corto; archivo con `templates/plan.md` si es largo) y pedir que ajuste o veto. Guardarlo en la sesión.
6. **Re-planificar** siempre que aparezca un prerrequisito faltante durante la enseñanza: añadir el nodo al árbol, anotarlo en el historial de replan, y solo entonces continuar.

## Preguntas de calidad antes de dar el plan por bueno

- ¿Puedo explicar por qué está cada nodo aquí — qué lo exige de algo *held* o de la meta? Si no → quítalo.
- ¿Hay algún componente *held* que aparece como nodo? → póda.
- ¿Hay algún nodo que sea "por si acaso" o "por completitud"? → apárcalo.
- ¿La meta se siente alcanzable con esto, o el árbol es tan grande que la lección se caerá? → acota o divide la meta en sesiones (la sesión actual se lleva la primera etapa).

## Salida

- Plan guardado en la sesión (o link a archivo de plan).
- Lista de aparcados.
- Fundamentos marcados con su motivación (si aplica).

## Reglas duras

- **El plan se busca, no se improvisa.** Esta fase es la de mayor apalancamiento de la sesión: la calidad de la lección se decide aquí.
- Un plan verificable > un plan completo: 6 nodos correctos que 15 vagos.
- El plan visible del learner es la vista gruesa; sus nodos no se corresponden uno a uno con los pasos de enseñanza. No lo presentes como una lista de pasos que se van a leer tal cual.

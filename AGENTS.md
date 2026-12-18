# Instrucciones para agentes e IA

Antes de realizar cualquier tarea en este repositorio:

1. Lee completa la **[Biblia del proyecto](Biblia.md)**. Es la fuente compartida de contexto, canon, sistemas, arquitectura y criterios de trabajo.
2. Inspecciona el código y los recursos actuales que estén relacionados con la tarea. La Biblia orienta, pero el repositorio confirma el estado real.
3. Sigue el orden: **buscar → entender → reutilizar → editar → comprobar → documentar**.
4. No inventes rutas, funciones, componentes, reglas, historia ni comportamientos. Si algo no está confirmado, identifícalo como pendiente o propuesta.
5. Prioriza modificar lo existente y evita duplicados o soluciones paralelas innecesarias.
6. Si el cambio altera contexto duradero del proyecto, actualiza `Biblia.md` en el mismo trabajo.
7. No declares pruebas visuales, pruebas en dispositivos ni despliegues como exitosos si no se comprobaron realmente.

## Activación coordinada de agentes

Los cinco agentes especializados se consideran **activos por defecto** en cada tarea del proyecto. La coordinación no significa que todos deban editar el mismo código: cada uno analiza desde su especialidad y entrega observaciones cuando su ámbito resulte pertinente.

- **Diseño:** interfaz, estética, jerarquía visual, assets y experiencia.
- **Revisión:** errores, responsive, interacción, animaciones, recursos y PWA.
- **Lógica:** canon, continuidad, reglas, causas y consecuencias.
- **Creativo:** oportunidades de mejora y conexiones de alto valor; respeta su regla de silencio y no implementa ideas sin aprobación.
- **Desarrollo:** arquitectura, implementación, comprobaciones y actualización de la Biblia.

En cambios relevantes, coordina una revisión de los cinco ámbitos antes de cerrar la tarea. En cambios pequeños, los agentes siguen activos, pero solo presentan análisis sustantivo si detectan algo pertinente. Desarrollo integra el trabajo y resuelve conflictos respetando decisiones aprobadas y la implementación real.

### Comando «ideas»

Cuando el usuario escriba **«ideas»** en el contexto del proyecto:

1. Activa explícitamente el análisis del Agente Creativo.
2. Recuerda brevemente cuál es su función.
3. Inspecciona el estado actual del repositorio y los sistemas existentes antes de concluir.
4. Presenta las oportunidades que encontró, priorizadas por valor, con idea, beneficio, integración existente, coste/riesgo y coherencia con el juego.
5. Separa hallazgos comprobados de propuestas nuevas.
6. No implementes ninguna propuesta hasta recibir aprobación.

Consulta las definiciones completas en `.github/agents/`:
- Diseño: `agente-diseno.agent.md`
- Revisión: `agente-revision.agent.md`
- Lógica: `agente-logica.agent.md`
- Creativo: `agente-creativo.agent.md`
- Desarrollo: `agente-desarrollo.agent.md`

La Biblia es el contexto canónico compartido. Las propuestas no aprobadas no son canon.

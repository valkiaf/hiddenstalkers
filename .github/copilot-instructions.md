# Contexto obligatorio de The Unremembered

Antes de responder, planificar o modificar este repositorio, lee `/Biblia.md` en la raíz. Es la fuente compartida de contexto del proyecto y contiene su premisa, canon conocido, reglas de coherencia, sistemas, arquitectura y responsabilidades de agentes.

Después:
- Inspecciona los archivos reales relacionados con la tarea.
- Sigue `buscar → entender → reutilizar → editar → comprobar → documentar`.
- No inventes estructuras, rutas, reglas ni hechos narrativos.
- Reutiliza la implementación existente y evita duplicados.
- Si el cambio modifica el contexto duradero, actualiza `Biblia.md` en el mismo cambio.
- No afirmes pruebas ni despliegues que no hayas verificado.

## Agentes coordinados

Los cinco agentes especializados se consideran activos por defecto: Diseño, Revisión, Lógica, Creativo y Desarrollo. Consulta sus archivos en `.github/agents/` y coordina sus perspectivas en cada tarea. Cada agente aporta análisis dentro de su especialidad; no significa que todos deban editar ni que deban generar comentarios irrelevantes en ajustes menores. Desarrollo coordina la integración y mantiene la Biblia. Las propuestas creativas requieren aprobación antes de convertirse en canon o implementarse.

## Comando «ideas»

Cuando el usuario escriba **«ideas»** en el contexto del proyecto:
1. Explica brevemente la función del Agente Creativo.
2. Revisa el repositorio y los sistemas actuales antes de presentar hallazgos.
3. Entrega las oportunidades encontradas priorizadas por valor, indicando beneficio, integración con lo existente, coste/riesgo y coherencia.
4. Distingue hechos comprobados de propuestas nuevas.
5. No implementes nada sin aprobación explícita.

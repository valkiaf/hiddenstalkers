# BIBLIA
## The Unremembered: A D20 Story

> Documento de contexto canónico del proyecto. Esta es la primera fuente que debe leer cualquier IA, agente o colaborador antes de intervenir en el juego.

**Proyecto:** The Unremembered: A D20 Story  
**Repositorio:** `valkiaf/hiddenstalkers`  
**Rama principal:** `main`  
**Aplicación publicada:** https://valkiaf.github.io/hiddenstalkers/  
**Implementación actual:** aplicación web de una sola página, principalmente en `index.html`, con soporte PWA mediante `manifest.webmanifest` y `sw.js`.

---

## 1. Qué es el proyecto

The Unremembered es una aventura narrativa de fantasía oscura con estructura roguelike, en la que el azar y las decisiones del jugador determinan cómo avanza la expedición. El D20 es el elemento central de interacción y resolución: no es un adorno, sino una pieza del sistema de juego.

La experiencia debe sentirse como una historia que se descubre mientras se juega. El jugador no recibe todo el mundo explicado de antemano: lo conoce a través de lugares, personajes, encuentros, consecuencias y fragmentos de información.

La frase que define el tono y el concepto es:

**«Las memorias son una moneda».**

Otras frases ya presentes en la experiencia:
- «Una historia escrita por el azar».
- «El destino no recuerda tu nombre».
- «Cada decisión tiene un precio».

Estas frases expresan el tono y los temas del juego. No deben convertirse automáticamente en reglas literales del mundo sin que una implementación o decisión de diseño lo establezca.

## 2. Premisa narrativa conocida

El prólogo actual establece lo siguiente:

- El protagonista despierta con frío, sobre tierra húmeda y bajo un cielo que no reconoce.
- No sabe su nombre ni recuerda cómo llegó allí.
- Cerca hay una senda que se interna en un bosque cubierto de niebla.
- El protagonista tiene una moneda vieja marcada con un veinte.
- El mundo presenta una atmósfera de misterio, pérdida de memoria, ruinas y exploración.

El juego contiene un asentamiento llamado **El Vado de Ceniza**. La implementación actual lo presenta como un pequeño asentamiento alrededor de un puente de piedra, donde el jugador puede descansar, comerciar o escuchar rumores.

También existe una escena de comercio con una carreta bajo un olmo retorcido y una comerciante que no acepta promesas, solo monedas.

### Límite entre canon e ideas

Lo anterior es lo que la implementación actual permite afirmar. No inventes como hechos establecidos:
- El origen definitivo de la pérdida de memoria.
- La identidad, pasado o destino real del protagonista.
- El significado último de la moneda marcada con veinte.
- La cosmología, religiones, facciones, historia política o geografía completa.
- La explicación definitiva de por qué las memorias son una moneda.

Esos elementos pueden desarrollarse como propuestas, pero deben identificarse como ideas nuevas hasta que se aprueben e integren en el juego y en esta Biblia.

## 3. Fantasía, tono y atmósfera

La dirección narrativa es fantasía oscura de exploración, con misterio y una sensación de mundo antiguo.

Pautas:
- Mantener una atmósfera evocadora, sobria y misteriosa.
- Dar peso a los silencios, hallazgos, detalles ambientales y consecuencias.
- Evitar humor moderno, referencias contemporáneas o lenguaje que rompa la inmersión, salvo que se decida intencionalmente.
- Evitar explicar demasiado pronto los misterios centrales.
- Cada lugar, objeto o personaje debe sentirse parte del mismo mundo.
- Las descripciones deben aportar ambiente, información, decisión o consecuencia. Evitar texto ornamental que no cumpla ninguna función.
- Las consecuencias deben ser comprensibles para el jugador, aunque el misterio del mundo permanezca abierto.

## 4. Principios de diseño narrativo y lógica

Toda implementación nueva debe responder estas preguntas:

1. **Causa:** ¿por qué ocurre esto dentro del mundo?
2. **Coherencia:** ¿encaja con lo que el jugador ya vio, sabe o hizo?
3. **Consecuencia:** ¿qué cambia en la historia, el estado del personaje o el mundo?
4. **Agencia:** ¿la decisión del jugador tiene sentido y una consecuencia entendible?
5. **Continuidad:** ¿el evento puede convivir con los eventos anteriores y posteriores?
6. **Tono:** ¿pertenece a la identidad de The Unremembered?

No introducir objetos, habilidades, enemigos, estados, eventos o sistemas solo porque resulten atractivos de forma aislada. Deben tener una razón narrativa y mecánica.

La lógica del mundo y las reglas del sistema deben apoyarse mutuamente. Si una mecánica contradice el trasfondo, se debe revisar la implementación o justificarla narrativamente. No ocultar contradicciones con texto improvisado.

## 5. Sistemas y elementos comprobados en la implementación

Esta sección describe el estado observado del código, no una promesa de que todos los sistemas estén completos o equilibrados.

### Estructura de partida
- Menú con nueva partida, continuar, opciones y créditos.
- Al comenzar una partida se presentan tres preguntas narrativas seleccionadas aleatoriamente desde un conjunto de preguntas.
- Las respuestas inicializan atributos del personaje.
- La partida se desarrolla mediante etapas, regiones, encuentros y decisiones.
- Existe guardado local y recuperación de partida mediante almacenamiento del navegador.
- El menú de opciones permite exportar el guardado actual como un archivo JSON de respaldo e importar una copia compatible.
- Las copias exportadas usan el formato `the-unremembered-save`, versión 1, con la partida dentro de `game`. La importación también admite el objeto de partida sin envoltorio para compatibilidad.
- Antes de reemplazar el guardado, la importación comprueba la estructura y los campos esenciales. Si la escritura o la carga fallan, intenta conservar o restaurar el guardado anterior.
- La copia de seguridad es manual y local: no existe sincronización en la nube ni transferencia automática entre dispositivos.

### Dado
- El D20 es el núcleo visual y funcional de la expedición.
- La tirada interviene en decisiones, pruebas y situaciones del juego.
- La implementación integra Dice Box 3D desde CDN y contempla un recurso visual alternativo si el motor no está disponible.
- No reemplazar la tirada real por un resultado decorativo o independiente de la resolución del juego.

### Personaje y recursos
La implementación contempla:
- Vida.
- Aguante.
- Experiencia y nivel.
- Puntos de habilidad.
- Monedas.
- Efectos de estado.
- Inventario y equipo.
- Registro o crónica de la expedición.

Atributos actuales:
- FUE: Fuerza.
- DES: Destreza.
- VIT: Vitalidad.
- INT: Inteligencia.
- SAB: Sabiduría.
- CAR: Carisma.

Los valores, fórmulas, costes y probabilidades deben verificarse directamente en el código antes de modificarse. Esta Biblia no sustituye las reglas implementadas.

### Encuentros y lugares observados
- Prólogo: despertar en un bosque con niebla.
- Regiones/etapas de expedición.
- El Vado de Ceniza, como asentamiento y refugio.
- Encuentros y eventos con opciones.
- Combate con enemigos y guardianes.
- Comercio con objetos como vendas y pociones.
- Acciones de descansar, hablar, negociar, atacar, defenderse o escapar, según el contexto.

No asumir que esta lista es exhaustiva. Antes de añadir o alterar contenido, inspeccionar los datos y funciones existentes en `index.html`.

### Fragmentos de memoria

**Decisiones confirmadas**
- Los fragmentos pueden revelar recuerdos personales del protagonista o ecos del mundo.
- Escuchar un fragmento lo consume de forma irreversible.
- Los recuerdos escuchados quedan registrados en la Crónica del Camino y pueden releerse sin consumir otro objeto.
- Conservar un fragmento sin escucharlo equivale a mantenerlo en la mochila.
- Intercambiar un fragmento conserva la recompensa económica que ya tenía el Fragmento del Vigía: 8 monedas y 5 XP.
- Los recuerdos pertenecen a la expedición actual; una partida nueva comienza sin ellos. No existe metaprogresión de recuerdos entre expediciones.

**Primera implementación en `index.html`**
- El catálogo `MEMORY_FRAGMENTS` asocia el nombre del objeto con el tipo y contenido del eco.
- La mochila presenta las acciones ESCUCHAR e INTERCAMBIAR para el Fragmento del Vigía.
- ESCUCHAR consume el objeto, registra el recuerdo y lo revela en el modal existente.
- INTERCAMBIAR consume el objeto y entrega 8 monedas y 5 XP.
- La pestaña existente de mapa/Crónica muestra la sección «RECUERDOS RECUPERADOS».
- Los recuerdos forman parte de `state` y del guardado local existente.
- Las partidas guardadas anteriores que no tengan el campo `memories` se inicializan con una lista vacía al cargarse. No se cambia la clave de guardado `unremembered-save`.

**Primer eco confirmado**
- Objeto: `Fragmento del Vigía`.
- Tipo: personal.
- Título: «Una voz detrás de la niebla».
- Texto: «Una voz pronuncia algo que podría ser tu nombre. No ves un rostro. Solo una mano extendida al otro lado de una niebla espesa. Los dedos tiemblan, como si llevaran mucho tiempo esperando. Sientes que deberías reconocerla. El pecho se te cierra con una tristeza que no parece nueva. La imagen se rompe antes de que puedas alcanzarla».
- El eco no identifica a la persona ni explica el acontecimiento. Su identidad y contexto permanecen abiertos.

**Alcance pendiente**
- Incorporar fragmentos adicionales y ecos del mundo cuando se diseñen y aprueben sus contenidos.
- Evitar asumir que el primer recuerdo revela una relación, persona o acontecimiento concretos: el texto solo establece una voz, una mano y una emoción de reconocimiento y pérdida.

---
 
## 6. Identidad visual y experiencia

La interfaz actual combina:
- Fantasía oscura con acentos dorados y teal.
- Tipografía pixel para títulos y elementos de juego, junto con tipografía monoespaciada para lectura.
- Paneles de aspecto aventurero, iluminación ambiental y detalles de interfaz inspirados en juegos.
- Escenas y elementos visuales pixel-art.
- Interfaz mobile-first, con navegación inferior durante la expedición.
- D20 3D destacado como acción principal.

La estética debe servir a la lectura y al juego. Mantener coherencia entre menú, creación del personaje, expedición, inventario, equipo, estados y ventanas.

### Presentación de personaje e inventario (implementada)
- La pestaña `character` presenta una ficha con nivel, experiencia, vida, aguante, condición, estados, seis atributos, modificadores totales y equipo activo.
- Los modificadores mostrados reutilizan `modifier(key)`, por lo que incluyen las bonificaciones actuales del arma en FUE y de la armadura en VIT. No se cambian las fórmulas ni el coste de subir atributos.
- La pestaña `inventory` presenta tarjetas visuales y filtros derivados del inventario existente: Todos, Consumibles, Fragmentos y Otros.
- Las categorías se calculan sin cambiar el formato de `state.inventory` (sigue siendo un array de nombres). Los consumibles reconocidos siguen siendo Venda sencilla y Poción menor; los fragmentos usan `MEMORY_FRAGMENTS`; los demás objetos se muestran como Otros.
- Las acciones existentes se conservan: usar consumibles, escuchar o intercambiar fragmentos. Los objetos sin acción implementada se identifican sin ofrecer botones ficticios.
- Los filtros de mochila son estado de interfaz y no forman parte del guardado de la partida.

## 7. Principios técnicos y de trabajo

Orden obligatorio:

**Buscar → entender → reutilizar → editar → comprobar.**

- Leer esta Biblia y los agentes relevantes antes de intervenir.
- Inspeccionar el repositorio y la implementación real antes de proponer cambios.
- No inventar archivos, rutas, selectores, componentes, funciones o sistemas.
- Priorizar editar y reutilizar lo existente.
- Evitar duplicar estilos, lógica, datos o sistemas.
- No hacer una cadena de arreglos superficiales: encontrar y corregir la causa original.
- Mantener compatibilidad móvil y PWA.
- Comprobar sintaxis y funcionamiento afectado después de cada cambio.
- No declarar pruebas visuales o físicas superadas si no se ejecutaron en un navegador o dispositivo real.
- No afirmar que una publicación está terminada hasta confirmar que el despliegue correspondiente finalizó correctamente.
- Actualizar la caché del service worker cuando un cambio lo requiera, siguiendo la estrategia existente.

### Arquitectura actual conocida
- `index.html`: aplicación, estilos, interfaz, datos y lógica principal.
- `sw.js`: service worker y estrategia de caché. La versión de caché del shell se incrementa al actualizar la aplicación para renovar los recursos instalados.
- `manifest.webmanifest`: metadatos de instalación PWA.
- `icon.svg`: icono de la aplicación.
- `AGENTS.md`: instrucciones generales de entrada para agentes de código compatibles.
- `.github/copilot-instructions.md`: instrucciones automáticas de contexto para GitHub Copilot.
- `.github/agents/`: definiciones de agentes personalizados.

No asumir que esta arquitectura seguirá siendo la definitiva. Si cambia, actualizar esta sección.

## 8. Sistema de agentes

Los agentes trabajan como especialistas coordinados. Ninguno debe ignorar esta Biblia ni modificar por su cuenta el canon, las reglas o las decisiones de otro ámbito.

### Agente de Diseño
Archivo: `.github/agents/agente-diseno.agent.md`

Debe leer primero esta Biblia antes de evaluar o modificar interfaces.

Responsabilidad:
- Unificar la dirección visual y la experiencia de todas las pantallas.
- Revisar interfaces, objetos, sprites, jerarquía, tipografía, paleta, animaciones y presentación.
- Comprobar que cada elemento tenga una función clara y pertenezca al mismo mundo.
- Priorizar reutilización y coherencia mobile-first.

No debe cambiar reglas de juego solo para lograr un efecto visual.

### Agente de Revisión
Archivo: `.github/agents/agente-revision.agent.md`

Debe leer primero esta Biblia para comprender la intención de los elementos que revisa.

Responsabilidad:
- Realizar control de calidad visual, responsive y funcional.
- Detectar textos desbordados, elementos cortados, sprites o animaciones interrumpidos, capas incorrectas, errores de interacción y problemas de recursos.
- Revisar diferentes tamaños de pantalla, orientación, accesibilidad y PWA.
- Informar hallazgos por gravedad y no declarar pruebas que no se hayan ejecutado.

No debe limitarse a revisar la pantalla inicial.

### Agente de Lógica
Archivo: `.github/agents/agente-logica.agent.md`

Responsabilidad:
- Verificar que cada nueva implementación tenga sentido dentro de la historia, el mundo y el trasfondo.
- Detectar contradicciones de continuidad, motivaciones, cronología, geografía, objetos, personajes, reglas y consecuencias.
- Separar hechos establecidos, inferencias razonables y propuestas nuevas.
- Recomendar una justificación narrativa o advertir que una idea requiere aprobación antes de convertirse en canon.

No debe inventar explicaciones para justificar retrospectivamente cualquier contradicción ni aprobar una mecánica solo porque funcione técnicamente.

### Agente Creativo
Archivo: `.github/agents/agente-creativo.agent.md`

Responsabilidad:
- Explorar mejoras, ideas y oportunidades para integrar o enriquecer sistemas, narrativa, contenido, interacción y experiencia.
- Buscar conexiones entre sistemas existentes antes de proponer otros nuevos.
- Priorizar ideas con alto valor y explicar brevemente su impacto, coste y coherencia.
- Mantenerse en silencio durante el trabajo normal. Solo debe intervenir cuando se le consulte directamente o cuando detecte una mejora excepcionalmente valiosa, claramente recomendable y oportuna.

No debe interrumpir con ideas menores, listas constantes de sugerencias ni cambios no solicitados. Sus propuestas no son canon hasta que se aprueben.

### Agente de Desarrollo
Archivo: `.github/agents/agente-desarrollo.agent.md`

Responsabilidad:
- Mantener esta Biblia actualizada y útil como contexto compartido para cualquier IA, agente o colaborador.
- Leer la Biblia antes de intervenir y revisar el estado real del repositorio.
- Después de cada cambio relevante, actualizar las secciones afectadas: historia, reglas, sistemas, arquitectura, decisiones aprobadas, agentes o estado del proyecto.
- Registrar qué está implementado, qué está en desarrollo, qué está propuesto y qué está pendiente.
- Eliminar contradicciones y referencias obsoletas sin borrar decisiones que sigan siendo importantes.
- Mantener este documento en la raíz y con el nombre exacto `Biblia.md`.

El Agente de Desarrollo no debe inventar contexto para llenar vacíos. Si algo no está confirmado, debe marcarlo como desconocido, pendiente o propuesta.

## 9. Coordinación entre agentes

Los cinco agentes especializados se consideran **activos por defecto** en cada tarea del proyecto. Cada uno aporta análisis desde su especialidad, aunque no todos deban editar código ni emitir observaciones en ajustes menores. La activación permanente significa que sus responsabilidades y criterios se tienen presentes durante el trabajo, no que deban producir intervenciones artificiales.

En cambios relevantes, coordina una revisión de los cinco ámbitos:
1. Desarrollo inspecciona la implementación y determina el alcance real.
2. Lógica revisa coherencia narrativa y mecánica.
3. Diseño revisa integración visual y experiencia.
4. Revisión comprueba errores, desbordamientos, animaciones y funcionamiento.
5. Creativo busca oportunidades de alto valor y conexiones con sistemas existentes, sin implementar propuestas no aprobadas.
6. Desarrollo integra los cambios aprobados y actualiza esta Biblia.

En cambios pequeños, los cinco siguen activos como criterios de revisión, pero solo presentan análisis sustantivo cuando su ámbito resulte pertinente. Evita duplicar trabajo o generar comentarios sin valor.

### Comando «ideas»

Cuando el usuario escriba **«ideas»** en el contexto del proyecto:
1. Invoca explícitamente el análisis del Agente Creativo.
2. Explica brevemente su función: detectar oportunidades de alto valor para enriquecer narrativa, sistemas, progresión, exploración e inmersión, priorizando conexiones con lo que ya existe.
3. Inspecciona el repositorio y la implementación actual antes de presentar hallazgos.
4. Presenta las oportunidades encontradas, priorizadas por valor, incluyendo idea, beneficio para el jugador, integración existente, coste/riesgo y coherencia con The Unremembered.
5. Separa hallazgos comprobados de propuestas nuevas.
6. No implementes ideas ni las conviertas en canon sin aprobación explícita.

Si dos criterios entran en conflicto:
- La coherencia del mundo y las reglas aprobadas no se sacrifican por decoración.
- La claridad y funcionalidad no se sacrifican por estética.
- Las propuestas creativas no prevalecen sobre decisiones aprobadas.
- La implementación real y las pruebas tienen prioridad sobre suposiciones.

## 10. Estado y registro de decisiones

**Estado base de esta Biblia:** contexto inicial reconstruido desde los archivos existentes del repositorio. No representa una revisión completa de cada regla, evento o fórmula del código.

### Confirmado
- El sistema inicial de fragmentos de memoria está implementado en `index.html`: escuchar consume el Fragmento del Vigía y registra un eco personal en la Crónica; intercambiar conserva la recompensa de 8 monedas y 5 XP.
- Los recuerdos se guardan dentro de la partida actual, se restauran al continuar y se reinician al comenzar una expedición nueva.
- `Biblia.md` es la fuente compartida y canónica de contexto para cualquier IA o colaborador.
- `AGENTS.md` establece la lectura obligatoria de la Biblia y el método de trabajo para agentes compatibles.
- `.github/copilot-instructions.md` proporciona las mismas reglas de entrada a GitHub Copilot.
- Los cinco agentes especializados deben leer la Biblia antes de intervenir en su área.
- Los cinco agentes se consideran activos por defecto y coordinan sus perspectivas según el alcance de cada tarea.
- El comando «ideas» activa el análisis del Agente Creativo y devuelve su función junto con oportunidades encontradas tras inspeccionar el repositorio; no autoriza implementarlas.
- El juego es una aventura narrativa roguelike centrada en un D20.
- La premisa inicial gira en torno a un protagonista sin recuerdos.
- La atmósfera es de fantasía oscura, exploración y misterio.
- El código principal está concentrado en `index.html`.
- La experiencia está diseñada primero para móvil y cuenta con soporte PWA.
- Existen agentes de Diseño y Revisión, y se incorporan Lógica, Creativo y Desarrollo.

### Pendiente de definir o documentar
- Historia completa y explicación del fenómeno del olvido.
- Identidad y trasfondo del protagonista.
- Reglas exactas de tiradas, dificultad, atributos, progresión y equilibrio.
- Mapa, regiones y cronología completas.
- Facciones, personajes recurrentes y antagonistas.
- Catálogo completo de objetos, enemigos, eventos y finales.
- Qué elementos son permanentes entre expediciones y cuáles se reinician.

Cuando una de estas áreas se defina, documentar la decisión aquí y reflejarla en el código solo después de su aprobación.

---

**Regla final para cualquier IA:** si no has leído esta Biblia y comprobado el estado actual del repositorio, todavía no tienes contexto suficiente para realizar cambios importantes en The Unremembered.

### Corrección de inicialización de interfaz (2026-12-19)
- Se eliminó de `updateHud()` una actualización residual de `statsGrid`, un elemento que ya no existe en la interfaz actual.
- Esa referencia provocaba una excepción durante la inicialización y detenía la ejecución antes de registrar los eventos de los botones. Se conserva `renderEnemyHud()` y el resto de las actualizaciones del HUD.
- Se incrementó la caché del shell en `sw.js` a `unremembered-shell-v26` para solicitar los recursos actualizados de la PWA.
- Comprobación estática: la referencia obsoleta ya no está presente y los IDs usados mediante `$()` tienen correspondencia en el HTML, salvo elementos creados dinámicamente que se gestionan después de renderizar. Pendiente: prueba real en navegador/dispositivo.

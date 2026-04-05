# Todos los Prompts.

Para éste ejercicio utilicé Claude Code Pro.

## Prompt 1

Actúa como un senior product manager con experiencia en productos SaaS B2B.

Basándote en el contexto de alto nivel del proyecto que está en la carpeta LTI-LR, genera un PRD que incluya: objetivos, stakeholders, user stories (formato "Como [usuario], quiero [acción] para [beneficio]"), requisitos técnicos, métricas de éxito, riesgos potenciales y criterios de aceptación.
El PRD tiene que estar optimizado para agentes de IA
Estructura el PRD en fases secuenciales donde cada fase:

1 - Tenga dependencias explícitas de fases anteriores

2 - Incluya criterios de aceptación verificables

3 -Defina explícitamente qué NO debe cambiar

4 - Sea completable en 5-15 minutos por un agente

Incluye también una sección "Non-goals" con lo que está fuera de alcance.

## Prompt 2

Actúa como un Product Owner senior con experiencia en metodologías ágiles.

A partir del PRD del producto, genera un product roadmap que esté separado en épicas y cada épica en User Stories
que cumplan los criterios INVEST. Para cada una incluye:

- Título descriptivo
- Historia en formato "Como [rol], quiero [acción], para [beneficio]"
- 3 criterios de aceptación en formato BDD (Dado que/Cuando/Entonces)
- Estimación de complejidad (S/M/L)
- Evaluación breve contra INVEST

Detalla todas las user stories en el archivo UserStories.md, y genera un User Story Map de todas ellas.
Pregúntame lo que precises si necesitas más detalles.

## Prompt 3

Para las User Stories en el archivo UserStories-LR.md necesito que generes los Acceptance Criteria basado en Behavior-Driven Development (BDD) en formato Given/When/Then (Gherkin). Incluye al menos un escenario del happy path, un escenario de error, y un edge case que un QA experimentado consideraría.

## Prompt 4

Actúa como un experto planificador de proyectos y partir de la Epic E1, usando la user storie US-01 — Aplicación a oferta desde career page, genera en el archivo Tickets-LR.md los tickets de trabajo con criterios de aceptación, estimación en story points y sugiere prioridad.

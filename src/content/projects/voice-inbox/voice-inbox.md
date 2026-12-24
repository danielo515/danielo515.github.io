---
title: Voice Inbox
description: A durable, AI-driven orchestrator for the voice notes I record on a smart ring
image: ./workflow-steps.jpg
featured: true
technologies:
- Typescript
- Effect-ts
- Effect Workflow
- Effect AI
- effect/ui
- SQLite
- OpenTelemetry
category: web-app
tags: ['effect-ts', 'typescript', 'nodejs']
---

I wear a ring that records short voice notes, and I wanted every one of them to end up in the right place without touching my phone.
Voice Inbox receives each note through a webhook, transcribes it again locally with whisper, compares both transcriptions and lets an LLM decide what should happen with it: turn on a light in Home Assistant, write it in my journal, log an activity, hand a task to an AI agent or open a coding thread.

The core of the project is a **durable workflow** built with Effect Workflow. Every note goes through the same steps (transcribe, compare, decide, prepare, confirm, dispatch and notify), and each step is persisted in SQLite:

- If the server restarts or a service is down, the workflow resumes exactly where it left off, with retries and backoff.
- Webhook deliveries are idempotent, so a retried request never runs a note twice.
- When the AI is not confident, or the action is sensitive, the workflow pauses and asks me, waiting for hours if it needs to. The first answer wins, from Telegram or from the dashboard, and I can edit what the AI prepared before confirming it.

![A note paused at the confirm step, waiting for my answer](./waiting-confirmation.jpg)

The AI part uses Effect AI with typed, schema-validated decisions, so the model output is just another value the workflow can trust.

The dashboard is built with **effect/ui**, the new UI framework that ships inside Effect itself: no React, server-rendered pages hydrated in the browser over a typed HttpApi, with live updates. Every note shows its steps as a diagram, labelled by who does the work: an AI model, the decision model, an agent, plain code or me.

Re-routing is where durability pays off. I can send a note to a different destination and pick the step it resumes from: the steps before it are kept, the old branch is drawn next to the new one, and nothing runs until I confirm.

![Re-routing a note: the kept steps, the step it resumes from and the old branch](./reroute-diagram.jpg)

Everything is observable: Effect's OpenTelemetry exporters send traces to Tempo and logs to Loki, and each note links to its trace in Grafana. The telemetry carries ids, routes, models and timings, never the text of a note.

<details lang="es">
<summary>Leer en español</summary>

Llevo un anillo que graba notas de voz cortas y quería que cada una acabase en el sitio correcto sin tocar el móvil.
Voice Inbox recibe cada nota por un webhook, la vuelve a transcribir en local con whisper, compara las dos transcripciones y deja que un LLM decida qué hacer con ella: encender una luz en Home Assistant, escribirla en mi diario, apuntar una actividad, encargar una tarea a un agente de IA o abrir un hilo de programación.

El corazón del proyecto es un **workflow duradero** construido con Effect Workflow. Cada nota pasa por los mismos pasos (transcribir, comparar, decidir, preparar, confirmar, despachar y avisar) y cada paso se guarda en SQLite:

- Si el servidor se reinicia o un servicio está caído, el workflow continúa exactamente donde se quedó, con reintentos y espera progresiva.
- Las entregas del webhook son idempotentes, así que una petición repetida nunca procesa una nota dos veces.
- Cuando la IA no está segura, o la acción es delicada, el workflow se pausa y me pregunta, esperando horas si hace falta. Gana la primera respuesta, por Telegram o desde el dashboard, y puedo editar lo que preparó la IA antes de confirmarlo.

![Una nota pausada en el paso de confirmar, esperando mi respuesta](./waiting-confirmation.jpg)

La parte de IA usa Effect AI con decisiones tipadas y validadas con esquemas, así que la respuesta del modelo es un valor más en el que el workflow puede confiar.

El dashboard está hecho con **effect/ui**, el nuevo framework de UI que viene dentro del propio Effect: sin React, páginas renderizadas en el servidor e hidratadas en el navegador sobre una HttpApi tipada, con actualizaciones en vivo. Cada nota muestra sus pasos como un diagrama, marcados según quién hace el trabajo: un modelo de IA, el modelo de decisión, un agente, código sin IA o yo.

Al re-enrutar es donde más se nota que el workflow es duradero. Puedo mandar una nota a otro destino y elegir desde qué paso se reanuda: los pasos anteriores se conservan, la rama antigua se dibuja junto a la nueva y no se ejecuta nada hasta que confirmo.

![Re-enrutar una nota: los pasos que se conservan, el paso desde el que se reanuda y la rama antigua](./reroute-diagram.jpg)

Todo es observable: los exportadores de OpenTelemetry de Effect mandan las trazas a Tempo y los logs a Loki, y cada nota enlaza a su traza en Grafana. La telemetría lleva ids, rutas, modelos y tiempos, nunca el texto de una nota.

</details>

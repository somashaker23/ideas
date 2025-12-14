# Stacked Currents Voice Architecture

A mental model and reference architecture for building **real-time voice systems**
that remain predictable, scalable, and calm under load.

This document describes a **stacked-current architecture** where work flows
downward through isolated processing layers, each scaled independently using
**magnetic hooks** (workers).

No framework assumptions. No vendor lock-in.

---

## Core Idea

The system behaves like a **vertical river**:

- **Currents define responsibility**
- **Hooks define capacity**
- **Gravity defines flow**

Audio, text, and responses move *downward* only when conditions are met.
Concurrency is explicit, observable, and tunable.

---

## The Stack

```

┌───────────────┐
│   VAD Current │
├───────────────┤
│   ASR Current │
├───────────────┤
│   LLM Current │
├───────────────┤
│   TTS Current │
└───────────────┘

```

Each current:
- Runs continuously
- Is isolated from others
- Accepts work only from the current above it
- Emits work only to the current below it

There is **no sideways flow**.

---

## VAD Current (First Gate)

The **Voice Activity Detection (VAD) current** sits at the top of the system.

Responsibilities:
- Accept raw audio frames
- Filter silence
- Buffer speech
- Decide when an utterance is complete

```

Audio Frames
↓
[VAD Current]
↓ (speech detected)
[ASR Current]

```

Silence never enters the system below this point.

VAD controls *when gravity applies*.

---

## Magnetic Hooks

Each current contains **magnetic hooks**.

A hook represents:
- One worker
- One model instance
- One processing slot

```

ASR Current
↓   ↓   ↓
[Hook][Hook][Hook]

```

Work entering a current is pulled by the **first available hook**.
Hooks operate independently and concurrently.

---

## ASR Current (Elastic by Design)

The ASR current transcribes utterances produced by VAD.

Single-hook setup:

```

ASR Current
↓
[ASR Hook #1]

```

Scaled setup:

```

ASR Current
↓   ↓   ↓
[ASR Hook #1]
[ASR Hook #2]
[ASR Hook #3]

```

Each hook:
1. Pulls one utterance
2. Transcribes it
3. Drops the result into the LLM current

Scaling ASR means **adding hooks**, not redesigning flow.

---

## LLM and TTS Currents

The same rules apply downstream.

### LLM Current
- Receives transcribed text
- Each hook performs inference
- Outputs responses to the TTS current

### TTS Current
- Receives text responses
- Each hook synthesizes audio
- Audio exits the system to the client boundary

```

LLM Current → TTS Current → Client

```

Each current is:
- Horizontally scalable
- Failure-isolated
- Backpressure-aware

---

## Gravity and Backpressure

Water moves **downward only**.

- Queues define how fast water can fall
- Saturated hooks create natural backpressure
- No stage floods another

Ordering is preserved **per utterance**, not globally.

Failures remain contained within a current and are handled by policy
(retry, drop, or upstream re-queue).

---

## Why This Beats Traditional Pipelines

Traditional pipelines:
- Hide concurrency
- Hard-code parallelism
- Collapse under uneven load

This model:
- Makes concurrency explicit
- Makes capacity tunable
- Makes bottlenecks visible

To scale:
- Add hooks

To debug:
- Inspect current depth
- Inspect hook occupancy

The system tells you where it’s slow.

---

## Complete Flow

```

Client
↓
VAD Current
↓
ASR Current (N hooks)
↓
LLM Current (M hooks)
↓
TTS Current (K hooks)
↓
Client

```

The river never stops flowing.  
Only the hooks decide how fast it moves.

---

## Final Principle

> **Currents define responsibility.**  
> **Hooks define capacity.**  
> **Gravity defines flow.**

Respect these three, and real-time voice systems become
predictable, scalable, and boring — in the best possible way.

---

## Status

This repository documents an **architecture and mental model**.
Implementation details are intentionally omitted.

Use it to:
- Design systems
- Review architectures
- Explain real-time voice flow to teams
- Avoid accidental complexity

---


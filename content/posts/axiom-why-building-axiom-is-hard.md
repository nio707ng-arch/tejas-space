---
title: "Why Building AXIOM Is Harder Than I Expected"
date: 2026-12-09
description: "A candid reflection on the difficulty of building AXIOM: not just writing software, but establishing the boundaries, authority and evidence that make a complex system dependable."
slug: axiom-why-building-axiom-is-hard
categories:
  - AXIOM Engineering Journal
  - Engineering Reflections
tags:
  - AXIOM
  - systems engineering
  - software architecture
  - engineering process
draft: true
---

# Why Building AXIOM Is Harder Than I Expected

*An honest account of what happens when one person tries to design and build a system that spans several difficult areas of engineering.*

I began AXIOM with an ambitious idea: build a platform that can coordinate capabilities, preserve decisions and context, and progressively take responsibility for more of its own engineering work.

The ambition was clear. The path was not.

I expected difficult programming problems. I did not fully anticipate how much effort would go into deciding who is allowed to do what, which component owns a fact, how a decision becomes durable, how a failure is recovered, and what evidence is sufficient to call a feature complete.

The executable can be small while the engineering problem behind it is enormous. Lines of code and binary size are poor measures of architectural difficulty.

## The work is bigger than the code

AXIOM touches several disciplines that are often handled by different specialists:

- software architecture and API design;
- operating-system boundaries and process isolation;
- identity, authentication and authorization;
- durable storage and crash recovery;
- distributed communication and failure handling;
- verification, auditability and operational reliability.

Each discipline has its own vocabulary, assumptions and failure modes. The challenge is not simply to make each part work independently. The parts must work together without silently taking authority that belongs somewhere else.

A component can be locally correct and still be wrong for the system.

A test can pass while an integration path remains incomplete. A specification can describe a boundary that the running process does not actually enforce. A successful write can say very little about whether the caller was entitled to make it.

These distinctions have become central to how I think about AXIOM.

## Some difficulty is inherent. Some is self-inflicted.

I have learned to separate two kinds of complexity.

**Inherent complexity** comes from the problem itself: identity, trust, durable history, isolation, recovery and coordination are genuinely difficult.

**Avoidable complexity** comes from how we organise the work: premature abstractions, overlapping specifications, repeated reconciliation, unclear ownership, too many parallel workstreams and implementation details being settled before the design is stable.

The answer is not to reduce AXIOM's ambition indiscriminately. It is to stop adding avoidable complexity to an already difficult problem.

That requires discipline. Every new abstraction should solve a concrete problem. Every new interface creates a compatibility obligation. Every authority boundary creates something that must be enforced and tested.

## The work that is least visible is often the most important

A feature demo is easy to understand. The work behind a trustworthy system is less visible.

For example, a journal may accept and persist a record. But a production design must also answer:

- Who authenticated the producer?
- Who was permitted to submit this record?
- Who controls the signing authority?
- What happens if the process stops during a write?
- Can recovery distinguish a complete commit from an interrupted operation?
- Can an independent verifier check the resulting evidence?

These are not decorative questions. They determine whether the mechanism can be trusted.

The same applies to execution isolation. Having a sandbox abstraction is not proof that the operating system enforces the intended restrictions. The enforcement path, failure behaviour and cleanup all matter.

## I have had to change how I measure progress

Counting modules, branches, work packages or passing unit tests can create an illusion of progress.

A more useful measure is whether a complete system behaviour has been demonstrated.

Can a request enter through the intended boundary, receive an independent authorization decision, produce a durable result, survive a restart and be verified afterwards?

That is a more meaningful milestone than several isolated components marked complete.

It also changes how I want to work: smaller vertical slices, explicit acceptance evidence, fewer speculative abstractions and a clear record of what remains unresolved.

## What I am learning as the architect

I do not need to personally become the world's best specialist in every discipline involved in AXIOM. I do need enough understanding to recognise weak assumptions, ask precise questions, evaluate trade-offs and insist on evidence.

That means learning to distinguish:

1. what has been proposed;
2. what has been specified;
3. what has been implemented;
4. what has been integrated;
5. what has been independently verified;
6. what has been demonstrated in operation.

Those are different states. Treating them as interchangeable is an easy way to overstate progress.

My background in electrical engineering, infrastructure and system administration gives me a practical appreciation for systems beyond diagrams and source code. AXIOM is forcing me to extend that experience into software architecture, distributed systems and security engineering.

## The ambition stays; the discipline must improve

There have been mistakes, rework and periods when the project felt much harder than it should. I do not want to hide that history, but I also do not want to turn every difficulty into a dramatic story.

The useful question is what the difficulty taught me and what will change as a result.

For AXIOM, the direction is becoming clearer: reuse mature mechanisms where possible, define authority before interfaces, prove the architecture through complete behaviours, and preserve decisions and evidence so that the project does not depend on memory.

I am still building AXIOM. I am also learning how to build it.

That second process is not separate from the first. It is part of the work.

---

*AXIOM Engineering Journal — a record of the decisions, experiments and lessons behind the system. This article is a working draft and may change as the project evolves.*

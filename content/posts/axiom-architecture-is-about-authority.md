---
title: "Architecture Is About Authority, Not Components"
date: 2026-12-09
description: "Why a system's architecture is defined less by its module diagram than by who owns truth, state, decisions and permission."
slug: axiom-architecture-is-about-authority
categories:
  - AXIOM Engineering Journal
  - Software Architecture
tags:
  - AXIOM
  - architecture
  - authority
  - identity
  - authorization
draft: true
---

# Architecture Is About Authority, Not Components

*The important architectural question is not only which components exist. It is who is entitled to make each decision.*

When designing a complex system, it is natural to begin with a component diagram.

There is a Core, a Kernel, a Journal, a Registry, a Runtime and a collection of capabilities. Each has a name, a responsibility and an interface. The diagram looks organised.

But a component diagram does not tell us whether the architecture is sound.

The harder questions are:

- Who owns the authoritative version of a fact?
- Who is allowed to change state?
- Who authenticates a request?
- Who grants permission?
- Who validates another component's claim?
- What happens when a component fails or behaves outside its contract?

These are questions about authority. If they remain unanswered, the component boundaries may exist only on paper.

## A module boundary is not automatically a trust boundary

Two Rust crates can be separate in a repository and still share excessive authority at runtime. Two services can have different names and still rely on caller-supplied identity. A clean interface does not prove that the caller is entitled to use it.

This distinction matters especially in a platform that coordinates independently developed capabilities.

A capability may describe what it can do. That description is not a permission grant. A registry may record that a capability is known. Registration is not activation. A planner may produce a structurally valid plan. Verification of that plan is not authorization to execute it.

The system must keep these decisions separate.

## Start with ownership questions

Before designing an interface, I now want to write down the ownership model.

| Concern | Question the architecture must answer |
|---|---|
| Identity | Which authority establishes who the caller is? |
| Admission | Who decides whether a request enters the system? |
| Authorization | Who decides whether the requested operation is permitted? |
| State | Which component owns the authoritative state transition? |
| Journal | Who is entitled to create and sign durable evidence? |
| Registry | Which information is authoritative, and which is only indexed or derived? |
| Execution | Which boundary constrains what a capability can actually do? |

The exact implementation can evolve. The ownership decision should not be left implicit.

## What the Journal work exposed

The Journal work made these questions concrete.

A record can be well-formed and its hash can be correct. A signature can be cryptographically valid. Yet the system may still have a serious authority problem if the caller is allowed to supply the producer identity or signing material that should be controlled by trusted system components.

Cryptography cannot repair an authority model that lets an untrusted caller choose the authority being asserted.

The architectural question is therefore not merely whether the record verifies. It is whether the system independently established that the producer and signing operation were permitted.

That is why producer authentication, admission, scoped write authority and signing-key custody are separate concerns rather than implementation details to hide behind one convenient API.

## Ownership should be visible in the design

A useful design makes it possible to trace a state transition:

1. A caller submits a request.
2. The system establishes the caller's identity through a trusted boundary.
3. An authority makes the admission or authorization decision.
4. The owning component performs the state transition.
5. The system records evidence of what happened.
6. Other components consume that evidence without silently becoming its authority.

This is a conceptual sequence, not a claim that every AXIOM path is already implemented end to end. It is the kind of sequence the implementation must eventually demonstrate.

## Derived information must not quietly become authority

Another recurring architectural distinction is the difference between authoritative data and derived data.

An index can make information searchable. A cache can make access faster. A registry view can make the current state easier to inspect. None of those conveniences should silently become the source of truth unless the design explicitly grants that role.

If a derived index is lost, can it be rebuilt? If two views disagree, which one wins? If a component reports a state transition, what durable evidence supports it?

These questions should have explicit answers.

## The practical design rule

I now want every significant component proposal to answer five questions before its API is treated as settled:

1. What does this component own?
2. What authority does it receive?
3. What authority must it never receive?
4. Which other component is allowed to validate or override its decisions?
5. How can the boundary be tested in the running system?

This does not remove complexity. It makes the complexity visible and reviewable.

A system is not well-architected merely because its modules are small or its interfaces are elegant. It is well-architected when responsibilities and authority are explicit, enforceable and supported by evidence.

**The component diagram tells us what exists. The authority model tells us whether the system can be trusted.**

---

*AXIOM Engineering Journal — working draft. The examples describe architectural questions and design intent; they should not be read as a claim that every boundary is already complete in production.*

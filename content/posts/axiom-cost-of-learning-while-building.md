---
title: "The Cost of Learning While Building AXIOM"
date: 2026-12-11
description: "A long-form reflection on architectural gaps, implementation-led discovery, the Python proof-of-concept question, and why AXIOM will continue with a disciplined Rust-first development process."
slug: axiom-cost-of-learning-while-building
categories:
  - AXIOM Engineering Journal
  - Engineering Reflections
tags:
  - AXIOM
  - systems engineering
  - software architecture
  - Rust
  - engineering process
  - verification
draft: true
---

# The Cost of Learning While Building AXIOM

*An honest reflection on architectural gaps, decisions made too early, the prototype we did not build, and the discipline required to keep a complex engineering project moving forward.*

There is a particular kind of difficulty that appears when a software project grows beyond the boundaries of an ordinary application. At first, the work looks like architecture, interfaces, components and implementation. Then the components begin to meet. Questions that seemed settled turn out to have more than one interpretation. A boundary that was clear in a diagram becomes less clear when two independent processes must enforce it. A successful test proves one behaviour, but leaves another important question unanswered.

AXIOM has brought me face to face with this kind of difficulty.

The project is ambitious. It is intended to coordinate capabilities, preserve decisions and execution history, enforce authority boundaries, and eventually support increasingly autonomous engineering workflows. Its design spans identity, Core, Kernel, planners, execution, communication, Journal, Registry and Forge. These are not simply modules that need to exchange data. They form a system in which responsibility, trust and continuity must remain coherent.

I expected the implementation to be challenging. What I underestimated was the amount of engineering work required to make the architecture complete enough that implementation could proceed without repeatedly discovering missing decisions.

This article is not an argument that AXIOM should have been designed perfectly before any code was written. That is unrealistic. It is an examination of where our process did not give us enough confidence, what we learned from implementation, and why the right response is to improve the development method rather than start another implementation or create another layer of process.

## The difference between a component design and a production architecture

One of the most important lessons has come from the Journal production work.

We had spent considerable effort defining components, responsibilities, interfaces and authority concepts. The design was not empty, and the work was not without value. But implementation exposed a gap between describing what components should do and specifying how the complete system would operate in production.

There are several levels of architecture, and they answer different questions.

A **component architecture** explains the responsibilities of individual components. What does Core own? What does Kernel enforce? What is the role of Journal? Which responsibilities belong to Registry?

A **system architecture** explains how those components interact. Which component calls which operation? What information crosses an interface? Which contracts must remain stable? Where does a decision originate, and where is it enforced?

A **deployment architecture** explains where those responsibilities actually reside. Are they in one process or several? Which operating-system identity owns each process? Where are keys held? Which communication channel crosses a trust boundary? What prevents a process from exercising authority that belongs to another process?

An **operational architecture** explains what happens over time. How does the system bootstrap? What happens when a process crashes? How are sessions recovered or revoked? What happens when storage is interrupted? How are upgrades performed? How does an operator establish that the system has returned to a valid state?

These levels are related, but they are not interchangeable.

A Rust type can express an intended boundary inside a program. It does not, by itself, establish a security boundary between operating-system processes. A logical separation of signing responsibilities does not prove that private key custody is physically isolated. A recovery function does not establish that every relevant process-restart sequence has been specified and tested.

The Journal work made these distinctions concrete. Questions about producer authentication and admission, signing authority, writer permits, durable recovery and production composition could not be answered only by looking at component APIs. They required us to reason about the complete deployment and trust model.

That is where our architecture was insufficiently complete.

## Did better architecture documents prevent this work?

Partly, yes. But the answer needs precision.

If we had settled the production topology, process ownership, communication contracts, key custody, lifecycle, failure semantics and verification strategy before beginning the production integration, we could have avoided some of the discovery and reconciliation that happened during implementation.

We should have asked, and answered, questions such as:

- Which process owns each authority?
- Which identity is allowed to invoke each operation?
- How is the caller authenticated across a process boundary?
- Where does each signing key reside, and which process can use it?
- What is the lifecycle of a session or writer permission?
- What happens if Core, Kernel or Journal restarts independently?
- How does recovery preserve authority rather than bypass it?
- What evidence demonstrates that the intended restrictions are actually enforced?

These are architectural questions, not details that should automatically be deferred to implementation.

However, it would be wrong to conclude that a larger collection of documents would have guaranteed a smooth implementation. Documents can be internally consistent and still fail to describe a workable system. They can also become stale as the implementation reveals facts that were not visible during design.

The failure was not simply that we did not write enough. It was that we did not sufficiently validate whether the architecture answered the difficult operational questions.

The corrective action is therefore not to create a large new documentation bureaucracy. It is to make design completeness meaningful. Before implementation begins, the architecture should establish the authority model, deployment topology, communication contracts, data and key ownership, lifecycle and recovery behaviour, failure semantics, and the evidence required for acceptance.

If those questions are unresolved, we should identify them explicitly. We should not let an implementation work package quietly become the place where fundamental architecture is decided.

## The hidden cost of discovering decisions during implementation

When implementation reveals a missing architectural decision, the cost is rarely limited to changing one function.

A newly discovered process boundary can affect the communication protocol, authentication model, error handling, deployment configuration, lifecycle management and tests. A change in authority ownership can affect interfaces across multiple components. A recovery requirement can alter persistence semantics and the order in which services start.

The original code may be small. The consequences of changing its assumptions can be large.

This is why some work packages take much longer than their names suggest. The work is not necessarily a matter of writing more code. It may involve discovering which behaviour is actually required, reconciling existing contracts, updating specifications, changing implementation seams and then proving that the revised design works.

There is also a human cost. When the same question is reopened in multiple discussions, branches or work packages, it becomes difficult to know which decision is authoritative. Context gets fragmented. Progress reports become harder to interpret. The team—or, in this case, the combination of me and the tools assisting the work—can spend time reconstructing intent instead of advancing the system.

That is avoidable complexity. It should not be confused with the inherent difficulty of building a secure, durable and recoverable platform.

## The Python proof-of-concept question

Another question deserves an honest examination: should we have built a small Python proof-of-concept before moving into Rust implementation?

Looking back at the earlier stage of the project, there is a reasonable argument that a small executable model could have exposed gaps in the end-to-end architecture. It could have demonstrated how an intent moves through the system, how components exchange messages, where admission happens, how execution is coordinated, and how Journal and Registry preserve continuity.

A prototype can make abstract assumptions visible. It can expose an awkward interface, an unclear responsibility or a lifecycle that looks straightforward in a diagram but is difficult to execute. A small multi-process model can also help explore restart and recovery scenarios before substantial production code is committed.

But there is an equally important counterargument: a full Python implementation would have been a second AXIOM.

We would have had to design and implement the same responsibilities twice. We would have needed to maintain two sets of interfaces and two interpretations of the architecture. Any change discovered in the Python version would then need to be reflected in Rust. The prototype could become a parallel product, with its own tests, abstractions and maintenance burden.

That would not necessarily save time. It could simply move the work into another codebase.

The distinction is between a **small reference model** and a **second implementation**. The former can be useful when a specific architectural uncertainty needs to be explored. The latter is duplication unless there is a clear reason to maintain two implementations.

At an earlier stage, a deliberately limited Python model might have helped validate some of AXIOM's system-level behaviour. It would not have proved production security, Rust correctness, operating-system enforcement or durable storage guarantees. It would have been an experiment to challenge the architecture, not a substitute for production engineering.

The question, however, is not whether a prototype could have helped at some earlier point. The question is whether building one now is the right decision.

I do not think it is.

## Why direct Rust development is now the better choice

AXIOM has moved beyond the stage where a separate Python implementation would provide enough value to justify its cost.

The architecture and codebase have developed substantially. We have established many of the core concepts, responsibilities and contracts. The current challenges are increasingly about making those contracts complete, enforcing them at real boundaries, integrating the production path and verifying failure behaviour.

A second implementation would not remove those responsibilities. It would add another set of moving parts.

Rust is already the chosen implementation language for the relevant system components. It gives us the opportunity to express important constraints in types, ownership and explicit interfaces, while still requiring us to enforce process-level and operating-system boundaries where those are necessary. We should validate the real architecture in the environment in which it is intended to run.

That means using focused Rust integration tests, executable vertical slices and actual operating-system processes. If the question concerns process isolation, the test should exercise separate processes. If it concerns restart behaviour, the test should stop and restart the relevant process. If it concerns authorization, the test should attempt an unauthorized operation and demonstrate that it is rejected. If it concerns durable recovery, the test should exercise interruption and recovery rather than merely testing a successful write.

This is a more direct form of validation. It avoids maintaining a parallel implementation while testing the properties that matter in the target system.

The conclusion is not that Python prototypes are inherently bad. It is that they are tools, not mandatory stages. We should use them only when a specific uncertainty justifies the cost. We should not introduce one now simply because, in hindsight, a prototype might have helped earlier.

## The implementation must validate the architecture, not silently replace it

There is another lesson here.

Implementation inevitably reveals things that design work cannot fully anticipate. That is normal. The problem begins when implementation decisions are made without being recognised as architectural decisions.

A developer may introduce a workaround to get two components communicating. A recovery path may be added to handle a crash scenario. An interface may be expanded because the original contract omitted necessary information. These changes can be reasonable, but they can also alter authority, lifecycle or trust assumptions.

If the change affects a system-level contract, it must be reflected in the architecture and decision record. Otherwise the source code and the documented design begin to describe different systems.

We need a disciplined feedback loop:

1. Start with an explicit architectural contract.
2. Implement a small, meaningful vertical slice.
3. Exercise the behaviour, including relevant failure cases.
4. Record any assumption that proved incomplete.
5. Decide whether the architecture or implementation is wrong.
6. Update the authoritative specification when a real design decision changes.
7. Continue only when the revised contract is clear enough to implement and verify.

This is not a demand that every line of code wait for a committee decision. It is a way to ensure that important architectural discoveries do not remain hidden in implementation details or conversational history.

## A passing test is evidence, but evidence has levels

AXIOM has also taught me to be more careful with the word *complete*.

A unit test can show that a function behaves as expected under a particular set of inputs. It cannot prove that the complete production workflow is correctly integrated. An integration test can show that components cooperate in a controlled environment. It cannot automatically prove that operating-system isolation is effective or that a signing key is protected from an unauthorized process.

I find it useful to distinguish several levels of engineering maturity:

1. **Designed:** the intended behaviour and responsibilities have been described.
2. **Specified:** the contracts, constraints and failure semantics are explicit enough to implement.
3. **Implemented:** the relevant code exists.
4. **Integrated:** the real components work together through the intended path.
5. **Independently verified:** evidence has been produced that the requirements are met, including relevant negative and failure tests.
6. **Operationally demonstrated:** the system has behaved correctly in its intended deployment and operating conditions.

These are not interchangeable labels. A feature can be implemented but not integrated. It can be integrated but not independently verified. A test suite can pass without proving the production deployment model.

This distinction matters especially for security and authority. A configuration setting that says a feature is enabled is not proof of enforcement. An interface that accepts an identity is not proof that the identity was authenticated. A cleanup method that exists is not proof that every resource is cleaned up on every failure path.

The evidence must match the claim.

## What we should change—and what we should not add

The response to these lessons should be a stronger development discipline, not a larger process.

For future work, before substantial implementation begins, we should review a compact set of questions:

- **Responsibility:** Is each component's ownership unambiguous?
- **Authority:** Who is allowed to perform each operation, and where is that permission enforced?
- **Deployment:** Which responsibilities share a process, and which require independent boundaries?
- **Communication:** Are message contracts, authentication and failure behaviour explicit?
- **Ownership:** Who owns the data, state, keys and durable records?
- **Lifecycle:** Are bootstrap, restart, revocation, recovery and shutdown defined?
- **Verification:** What tests and independent evidence will demonstrate the required properties?

This should be a design-completeness check, not another elaborate work package. It should not create a new repository, a new approval hierarchy or a parallel documentation system.

We should also resist the temptation to respond to every difficulty by introducing another abstraction. Sometimes the right solution is a mature operating-system mechanism, a simpler interface, a clearer ownership rule or a focused test. Complexity should be justified by a concrete requirement.

The same discipline applies to work packages. A work package should have a clear scope, dependencies, acceptance criteria and evidence. It should not become an open-ended container for discovering the architecture while implementation is already underway. When a fundamental uncertainty is found, we should make it visible and resolve it at the right level.

Finally, we need to preserve continuity. Decisions, unresolved questions, implementation status and verification evidence should be recorded in their authoritative locations. The engineering journal can explain the journey, but it must not become a substitute for the specifications, ADRs, issue records or project registry.

## What I would do differently if starting again

If I were starting AXIOM again, I would not begin by writing a complete Python version. Nor would I attempt to document every possible implementation detail before writing any code.

I would first define the system's central responsibilities and authority boundaries. I would then work through the deployment and operational architecture early enough to identify which boundaries must exist between real processes, where sensitive state belongs, and how the system behaves when components fail.

For the most uncertain system-level behaviour, I would use the smallest experiment capable of challenging the design. That might be a sequence diagram, a contract test, a small executable model or a multi-process Rust vertical slice. The choice would depend on the uncertainty—not on a fixed rule that every subsystem needs a prototype.

Then I would implement the production path in Rust, one meaningful vertical slice at a time. Each slice would demonstrate a complete behaviour and include the failure cases that matter to that behaviour. I would keep the specifications aligned with the implementation and distinguish implementation progress from verification progress.

Most importantly, I would make unresolved architectural decisions visible before they turn into hidden implementation assumptions.

This approach would not eliminate hard engineering. It would make the hard engineering more deliberate.

## The work was not wasted, but the process must learn

It is tempting to look at the time spent on architectural reconciliation and conclude that the work was wasted. That would be too simple.

The Journal work exposed questions that needed real answers. The production integration forced us to distinguish logical authority from enforceable authority, and successful persistence from crash-consistent recovery. The security work has reinforced that intended restrictions are not the same as operating-system enforcement. These discoveries have made the system's requirements more concrete.

But learning through implementation is expensive when the same discovery causes repeated redesign, branch reconciliation or changes across several work packages. We should not romanticise that cost or pretend that every rework cycle was inevitable.

Some of it was the price of tackling a difficult problem. Some of it was avoidable, and our planning process should have caught more of it.

I also have to recognise my own role as the person setting the direction. Ambition does not excuse unclear decisions. A project can have a compelling long-term vision and still need much more careful sequencing. The responsibility is not only to decide what AXIOM should become, but to create a development path that makes progress measurable and sustainable.

That is a different kind of architectural responsibility.

## Building AXIOM is also teaching me how to engineer systems

My background has given me practical experience with infrastructure, servers, networking, virtualization, storage and operations. AXIOM is taking that experience into deeper areas of software architecture, distributed systems, security engineering, Rust and reliability.

I am learning that designing a system is not the same as engineering one.

A design can express a sound idea. Engineering must establish that the idea survives real interfaces, independent processes, failures, recovery and operational constraints. It must also provide evidence that allows someone other than the original designer to verify the result.

This is a demanding transition, particularly when one person is carrying the architectural direction while relying on AI-assisted tools for much of the research, implementation and review. Those tools can accelerate work, but they do not remove the need for clear decisions, independent verification or human responsibility. They can also amplify ambiguity if the source of truth is unclear or if implementation proceeds on assumptions that have not been settled.

The lesson is not to stop using these tools. It is to govern their work with the same discipline expected of any engineering process: explicit scope, authoritative contracts, reviewable changes and evidence.

## The principle going forward

AXIOM does not need a second implementation. It does not need another blog, another repository or a new layer of process to compensate for the problems we have encountered.

It needs a more reliable connection between architecture, implementation and evidence.

We will continue with Rust as the production implementation path. We will use prototypes selectively rather than by habit. We will resolve important authority, deployment and lifecycle questions before they become expensive implementation discoveries. We will test real system behaviour, including failure and recovery. And we will be precise about what has been designed, implemented, integrated and verified.

I do not expect the next stages to become easy. Identity, trust, isolation, durable history and recovery remain difficult engineering problems. But difficulty should come from the problem we are solving—not from repeatedly discovering that we have not decided how to solve it.

That is the change I want AXIOM to represent: not an attempt to avoid mistakes, but an engineering process that exposes them early, records them honestly and turns them into better decisions.

**The goal is not to write more code, more documents or more prototypes. The goal is to make each engineering decision carry enough clarity and evidence that the next step does not have to rediscover it.**

---

*AXIOM Engineering Journal — a record of the decisions, experiments and lessons behind the system. This article is a working draft and may change as the project evolves.*

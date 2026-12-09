---
title: "A Passing Test Is Not Production Proof"
date: 2026-12-09
description: "The gap between a component test passing and a complete system being integrated, recoverable and independently verified."
slug: axiom-a-passing-test-is-not-production-proof
categories:
  - AXIOM Engineering Journal
  - Verification
tags:
  - AXIOM
  - testing
  - integration
  - reliability
  - verification
draft: true
---

# A Passing Test Is Not Production Proof

*Tests are essential, but the evidence they provide has a boundary. Engineering discipline begins by being precise about that boundary.*

A green test suite is reassuring. It tells us that the tested behaviour passed under the conditions represented by those tests.

It does not automatically tell us that the production system works.

That distinction sounds obvious. In a large project, it is surprisingly easy to forget.

A library can pass all its unit tests while the application that uses it is not wired correctly. An integration test can pass in a development harness while the production process uses a different composition path. A write can succeed in the normal case while crash recovery remains unproven.

The problem is not testing. The problem is claiming more than the test actually demonstrates.

## Six different levels of engineering evidence

During AXIOM development, I have found it useful to distinguish six maturity levels.

| Level | What it means |
|---|---|
| Designed | The intended behaviour and boundaries have been reasoned about. |
| Specified | The requirements and contracts have been written down. |
| Implemented | Code exists for the intended mechanism. |
| Integrated | The real components are connected through the intended runtime path. |
| Independently verified | Evidence checks the behaviour and relevant boundaries, not just the implementation's own assumptions. |
| Operationally proven | The system has demonstrated the required behaviour under realistic operation and failure conditions. |

These levels are not interchangeable. A specification is not an implementation. A unit test is not production integration. A successful development run is not necessarily operational assurance.

A status report should say which level has been reached.

## The Journal example

The Journal work illustrates why this matters.

A test may prove that a record can be serialized, committed and read back. That is useful evidence about the storage path.

A production system must answer additional questions:

- Does the real Core-to-Kernel-to-Journal path use the same admission rules?
- Is producer identity established by the trusted boundary rather than accepted from the caller?
- Is write authority scoped to the intended operation?
- Does a restart recover a consistent state after an interrupted write?
- Are filesystem durability assumptions tested on the actual storage path?
- Can the resulting record be verified independently?

A test that does not exercise these conditions cannot be used as evidence that they are satisfied.

It may still be a good test. We simply need to describe what it proves.

## Test the seams, not only the components

Many serious defects appear where components meet.

A storage component may be correct in isolation, but the caller may pass the wrong identity. A kernel may make an authorization decision, but the production composition may bypass it. A cleanup routine may work when called directly, but the lifecycle manager may never invoke it.

This is why vertical-slice testing matters.

A useful vertical slice follows one meaningful operation through the real boundaries:

**Request → identity and admission → authorization → state transition → durable journal record → recovery and verification.**

The point is not to test every possible feature in one enormous test. It is to prove that one complete behaviour crosses the intended boundaries and preserves its guarantees.

## Failure tests are not optional extras

Normal-path tests answer whether a system works when everything goes as expected.

Reliability requires asking what happens when it does not.

For a durable operation, useful failure scenarios include:

- process termination during a write;
- restart after a partially completed operation;
- duplicate submission;
- corrupted or incomplete state;
- unavailable dependency;
- rejected authorization;
- cleanup after an interrupted execution.

The exact scenarios depend on the contract. The principle is that recovery and rejection behaviour are part of the feature, not later hardening work.

## Independent verification matters

There is also a difference between a system reporting that it is correct and an independent mechanism checking the evidence.

If the same implementation both creates a record and supplies every assumption used to validate it, a shared defect can go unnoticed.

Independent verification does not mean every project needs a separate organisation or a huge formal-methods programme. It means the verification path should not blindly trust the claims it is supposed to check.

For example, a verifier should derive or check the expected properties from the authoritative contract and durable evidence, rather than accepting a success flag from the component under examination.

## How I want to report progress

I want AXIOM work reports to distinguish:

- tests executed and their scope;
- integration paths actually exercised;
- failure and recovery scenarios covered;
- known limitations;
- evidence that remains outstanding.

"All tests pass" is a useful statement only when accompanied by what was tested.

A more precise statement might be: "The storage unit and recovery tests pass; the production composition path and independent assurance remain outstanding."

That sentence sounds less impressive. It is much more useful.

## The lesson

Passing tests are necessary. They are not a universal certificate of correctness, security or production readiness.

The engineering task is to connect each claim to the evidence that supports it, and to keep unproven assumptions visible.

**Do not ask only whether the tests pass. Ask what claim those tests are entitled to support.**

---

*AXIOM Engineering Journal — working draft. The examples are intended to explain evidence boundaries, not to assert that every listed production guarantee has already been achieved.*

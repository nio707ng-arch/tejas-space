---
title: "Building Security Through Evidence, Not Assumptions"
date: 2026-12-09
description: "What security reviews taught me about the difference between a designed control, an implemented mechanism and an enforced boundary."
slug: axiom-security-evidence-not-assumptions
categories:
  - AXIOM Engineering Journal
  - Security Engineering
tags:
  - AXIOM
  - security
  - sandboxing
  - defense in depth
  - verification
draft: true
---

# Building Security Through Evidence, Not Assumptions

*Security is not established by naming a control or writing an interface. It is established by showing that the control is enforced under the conditions that matter.*

When designing a security boundary, it is easy to confuse the presence of a mechanism with the guarantee we expect from it.

A sandbox type exists. An egress policy can be evaluated. A cleanup method is available. A signature-verification function has been written.

Those are implementation facts. They do not, by themselves, prove that an untrusted workload is contained, that network access is restricted, that resources are cleaned up, or that an artifact is authentic.

AXIOM's security work has repeatedly reminded me to ask a more demanding question:

**What evidence demonstrates that the intended boundary is actually enforced?**

## Design intent and enforcement are different things

A security design may say that a workload cannot access the host filesystem or make arbitrary network connections.

To support that claim, the running system must apply operating-system controls, configure them correctly, handle errors safely and prevent alternate paths from bypassing them.

A policy decision in application code is not the same as kernel-enforced isolation.

A trait named for egress does not prove that all network traffic passes through it.

A cleanup function does not prove that every lifecycle path calls it.

A signature-verification capability does not prove that verification is enabled for every relevant artifact.

The names of abstractions describe intent. Tests and runtime evidence must establish behaviour.

## Security reviews are useful because they challenge assumptions

During AXIOM sandbox work, the review process raised questions across several layers:

- whether the host kernel supports the isolation mechanism being relied upon;
- whether egress restrictions are actually enforced rather than merely evaluated;
- whether policy defaults fail safely;
- whether IPv4 and IPv6 paths receive equivalent treatment;
- whether connection state is handled during teardown;
- whether cleanup is connected to the actual lifecycle;
- whether signature verification is mandatory where the security contract requires it.

These are examples of the kinds of questions an assurance review must ask. They are not details to hide behind a single statement that "sandboxing is implemented."

The review changes the work from checking whether code exists to checking whether the security property survives the real execution path.

## A useful evidence ladder

I find it helpful to separate security claims into levels:

| Level | Evidence |
|---|---|
| Intended | A threat model or design states the required property. |
| Represented | An implementation contains a mechanism intended to provide it. |
| Configured | The mechanism is configured with the required policy. |
| Enforced | The operating system or trusted boundary actually enforces the restriction. |
| Tested | Positive and negative tests demonstrate expected behaviour. |
| Assured | Independent review and operational evidence support the claim, including relevant failure cases. |

A project should report the level it has reached rather than compressing all of them into "secure."

## Negative tests matter

A successful workload launch tells us that the allowed path works.

It does not tell us that prohibited actions are blocked.

For a sandbox, verification should include attempts to cross the boundaries the design claims to enforce. It should also test failure conditions: what happens when a required kernel feature is unavailable, a policy cannot be applied, a firewall rule fails to install, or teardown is interrupted?

A secure design must define what happens when enforcement cannot be established. Continuing as though the restriction were active can turn a protective control into a false assurance.

The exact response depends on the threat model, but the failure must be explicit and observable.

## Defense in depth is not a collection of labels

Multiple controls are valuable when they provide independent or complementary protection.

But adding several layers does not automatically create defense in depth. If every layer trusts the same caller-supplied identity, shares the same unchecked assumption, or can be bypassed through one unprotected path, the apparent layers may provide little additional assurance.

Each control needs a defined purpose, an owner, an enforcement point and a way to test its failure behaviour.

## What I want security completion to mean

For AXIOM, I want a security-related work package to close only when it can identify:

1. the threat and security property being addressed;
2. the authority responsible for enforcing the control;
3. the actual enforcement mechanism;
4. the supported platform and configuration assumptions;
5. tests showing both permitted and prohibited behaviour;
6. failure and cleanup behaviour;
7. independent review or other assurance evidence appropriate to the risk.

This is more demanding than checking off an implementation task. It is also more honest.

## The lesson

Security is not a property that can be inferred from architecture diagrams, interface names or successful happy-path tests.

A control must be configured, enforced and tested. Its assumptions must be explicit. Its failure modes must not silently disable the protection it was meant to provide.

**Do not claim a security boundary because the code intends one. Claim it when the running system provides evidence that the boundary holds.**

---

*AXIOM Engineering Journal — working draft. This article intentionally stays at the level of security engineering lessons and omits operationally sensitive implementation details.*

---
name: reverse-engineering
description: Use when asked to work out how an existing app, program, file format or API works from its code, binaries or behaviour, especially when source or documentation is missing.
---

# Reverse engineering

Work from evidence to explanation. Every claim about the system is either **observed** (seen in code, output or traffic) or **inferred**, and the write-up says which.

## Scope first

Establish what the target is, what question needs answering, and that the user may analyse it (their own, open source, licensed to permit it, or an authorized engagement). Do not defeat licensing or DRM, or extract other people's credentials or data. Run unfamiliar binaries only in an isolated sandbox.

## Method

1. **Inventory:** file types, languages, dependencies, entry points, config (`file`, `strings`, manifests).
2. **Static reading:** follow one user-visible behaviour from entry point to output. Unpack or decompile only as far as the question needs.
3. **Dynamic observation:** run it with known inputs, change one thing at a time, and record logs, file changes and network calls (`strace`, `ltrace`, a debugger, a local proxy).
4. **Hypothesize and test:** predict what a new input will do, then check.
5. **Stop** when the question is answered. Mapping the whole system is a different task.

## Report

- The answer to the question
- How it works: components and data flow
- Evidence for each claim, marked observed or inferred
- Unknowns, and what would resolve them

## Common mistakes

| Mistake | Instead |
|---|---|
| Trusting names (`validateUser` may not validate) | Read the body or test it |
| Reading everything top to bottom | Trace one behaviour |
| Presenting a guess as fact | Mark it inferred, or test it |

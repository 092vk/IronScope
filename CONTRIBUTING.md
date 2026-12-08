# Contributing to IronScope

Thanks for your interest in IronScope. The project is currently in its product-definition and research phase.

## Before implementation begins

Useful contributions include:

- Describing real Linux debugging workflows that are cumbersome today.
- Identifying relevant kernel interfaces, sysfs/procfs paths, and existing utilities.
- Reviewing subsystem feature lists for omissions or incorrect assumptions.
- Reporting distribution- or architecture-specific differences.
- Suggesting safe ways to expose potentially disruptive operations.

## Principles for proposals

Please keep proposals:

1. Grounded in an actual Linux workflow.
2. Clear about required privileges and possible side effects.
3. Portable where possible, with limitations documented.
4. Honest about optional tools and kernel configuration dependencies.
5. Explicit about whether an action is read-only, state-changing, or destructive.

## Development workflow

Implementation conventions, testing requirements, and pull-request guidance will be added after the architecture and initial codebase are established.

For now, open an issue or discussion with the problem, the workflow you use today, and the outcome you would expect IronScope to provide.

# Scope and Boundaries

This document defines the initial product boundary. The lists are an inventory to validate, not a promise that every item will ship in the first release.

## In scope

| Area | Included |
| --- | --- |
| Hardware | Discovery, identity, topology, driver association, status |
| Protocols | Interface discovery, safe inspection, selected controlled operations |
| Kernel | Modules, drivers, firmware, Device Tree, configuration |
| Logs | Kernel, journal, boot, service, device-related messages |
| Networking | Interface state, addressing, routes, DNS, wireless and connectivity |
| System | Services, processes, filesystems, resources, thermal and power |
| Developer tools | Contextual access to existing debugging utilities |

## Out of scope for the initial product

- AI or natural-language agent workflows.
- A graphical desktop application.
- Replacing kernel utilities or system administration tools.
- Automated tuning or autonomous repair.
- Remote fleet management.
- A plugin marketplace.
- Distribution-specific package management.

These may be reconsidered only after the core local TUI proves useful.

## Operating assumptions

- IronScope runs on an existing Linux installation.
- Some features depend on kernel configuration, permissions, hardware, or optional utilities.
- The application should report missing capabilities clearly.
- A feature should not fail the whole application because one tool or interface is absent.
- Read-only inspection is the default; changes require deliberate user action.

## Release strategy

The first useful release should favor reliable discovery, inspection, and log correlation over broad but shallow command coverage.

## Scope-change rule

A proposed feature should answer:
1. Which user problem does it solve?
2. Which Linux subsystem does it belong to?
3. What information source or utility provides the data?
4. Does it require elevated privileges?
5. Can it change hardware or system state?
6. How will unsupported systems be handled?

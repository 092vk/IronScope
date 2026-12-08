# Architecture Notes

Architecture is intentionally not finalized. This document records constraints and questions to answer before implementation.

## Design goals

- Modular subsystem views.
- Shared discovery, command execution, permissions, and log services.
- Clear separation between data collection and presentation.
- Graceful handling of missing utilities and unsupported interfaces.
- Responsive TUI without blocking on slow hardware queries.
- Safe cancellation and cleanup of child processes.
- Testable parsers and collectors.

## Candidate high-level structure

```text
Application
├── TUI / navigation
├── Application state
├── Shared services
│   ├── command runner
│   ├── permissions and capability detection
│   ├── log access
│   ├── refresh / event handling
│   └── output and export
└── Subsystems
    ├── hardware
    ├── protocols
    ├── kernel_drivers
    ├── logs
    ├── networking
    ├── system
    └── developer_tools
```

This is a conceptual map, not a prescribed Rust module layout.

## Important architectural questions

1. Which information should be read directly from sysfs/procfs versus collected through existing utilities?
2. How should command output be parsed and version differences handled?
3. Should collectors expose typed domain models or normalized key/value records?
4. How should background tasks communicate with the TUI?
5. How should hotplug and kernel events refresh device inventory?
6. How should optional capabilities be detected and represented?
7. How should privileges be elevated without running the entire application as root?
8. How should long-running interactive tools be handed off to and resumed from the TUI?
9. What test strategy can cover machines without the target hardware?

## Initial technology candidates

Rust, Ratatui, Crossterm, Serde, TOML, and tracing are candidates. Dependencies should be kept focused and justified.

## Architecture decision records

Significant decisions should be recorded as small documents under this directory once design work begins.

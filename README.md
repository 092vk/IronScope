# IronScope

<p align="center">
  <img src="assets/ironscope.svg" alt="IronScope logo" width="180">
</p>

<h3 align="center">See inside your Linux system.</h3>

<p align="center">
  A terminal-native workspace for Linux hardware inspection, diagnostics, and debugging.
</p>

<p align="center">
  <strong>Hardware · Drivers · Protocols · Kernel · Logs · One interface</strong>
</p>

---

## Why IronScope?

Linux exposes the information needed to understand a system through many different places: sysfs, procfs, debugfs, tracefs, the kernel ring buffer, the system journal, and a large collection of command-line utilities.

That power is valuable, but using it often means remembering commands, flags, device paths, log locations, and subsystem-specific procedures.

**IronScope brings those workflows together in one discoverable terminal interface.**

The goal is not to replace Linux tools. It is to make them easier to discover, use, and correlate.

## Project status

<sub>Early product definition — implementation has not started.</sub>

The current work is focused on agreeing the product scope, documenting useful workflows, mapping features to Linux interfaces, and designing an architecture before implementation.

## Planned areas

| Area | What it covers |
| --- | --- |
| Hardware Explorer | Discover and inspect USB, PCIe, storage, GPU, NPU, audio, network, and other devices |
| Protocol Explorer | Inspect I²C, SPI, UART, GPIO, PWM, CAN, USB, and PCIe interfaces |
| Kernel & Drivers | Modules, driver bindings, firmware, Device Tree, kernel configuration |
| Logs & Diagnostics | Kernel messages, journal, boot logs, filtering, and device-correlated logs |
| Networking | Interfaces, routes, DNS, Wi-Fi, Ethernet, firewall, and connectivity |
| System Explorer | Processes, services, filesystems, memory, thermal, and power |
| Developer Tools | Workflows around GDB, perf, ftrace, tracefs, debugfs, and build tools |

See [the product specification](docs/PRODUCT_SPEC.md) and [the scope](docs/SCOPE.md) for details.

## Design principles

- **Discoverability:** common operations should be findable without memorizing command syntax.
- **Context:** device details, driver information, and relevant logs should be connected.
- **Transparency:** show the underlying command or interface used whenever practical.
- **Read-only first:** inspection should be safe and useful without elevated privileges.
- **Explicit operations:** potentially disruptive actions require clear confirmation.
- **Graceful degradation:** missing utilities, permissions, or kernel interfaces should be explained rather than treated as fatal.
- **Portable by design:** target both desktop Linux and embedded Linux, across x86_64 and ARM64.

## Initial technical direction

- Language: Rust
- TUI: Ratatui
- Terminal backend: Crossterm
- Configuration: TOML
- Serialization: Serde
- Diagnostics/logging: tracing

These are initial choices and may be revised during architecture research.

## Documentation

- [Vision](docs/VISION.md)
- [Product specification](docs/PRODUCT_SPEC.md)
- [Scope and boundaries](docs/SCOPE.md)
- [Feature inventory](docs/features/)
- [Architecture notes](docs/architecture/README.md)
- [Roadmap](docs/roadmap/ROADMAP.md)
- [Contributing](CONTRIBUTING.md)

## Current milestone

**Milestone 0 — Product definition**

1. Confirm the product boundaries.
2. Break each subsystem into concrete user-facing features.
3. Map features to Linux data sources and existing utilities.
4. Design the application architecture.
5. Start implementation with a small, useful read-only foundation.

No implementation is being promised until the research and design stages are complete.

## Contributing

IronScope is being designed in the open. Early feedback on workflows, Linux interfaces, hardware coverage, and portability is welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

IronScope is licensed under the MIT License. See [LICENSE](LICENSE).

# Roadmap

This roadmap describes an intended sequence, not delivery dates. Scope and ordering may change as research reveals dependencies.

## Milestone 0 — Product definition

- [x] Establish project vision and initial functional areas.
- [x] Create product and feature documentation.
- [ ] Review and refine the scope.
- [ ] Validate feature inventory against real Linux workflows.

## Milestone 1 — Linux interface research

- [ ] Map hardware discovery sources.
- [ ] Map sysfs and procfs attributes by subsystem.
- [ ] Identify relevant existing utilities and version differences.
- [ ] Research permissions and capability requirements.
- [ ] Document distribution and architecture differences.
- [ ] Define safe versus state-changing operations.

## Milestone 2 — Architecture

- [ ] Choose application state and navigation model.
- [ ] Define subsystem and collector interfaces.
- [ ] Design asynchronous command execution and cancellation.
- [ ] Design capability detection and error reporting.
- [ ] Define testing strategy and fixtures.
- [ ] Record key decisions.

## Milestone 3 — Small useful foundation

- [ ] Create the Rust application.
- [ ] Implement TUI shell and navigation.
- [ ] Add system summary.
- [ ] Add read-only kernel information.
- [ ] Add searchable kernel log view.
- [ ] Add basic hardware inventory.

## Milestone 4 — Core subsystem coverage

- [ ] Hardware detail views.
- [ ] Device-aware log correlation.
- [ ] Kernel and driver inspection.
- [ ] Networking.
- [ ] Storage and system services.
- [ ] USB and PCIe views.

## Milestone 5 — Embedded and protocol workflows

- [ ] I²C.
- [ ] SPI.
- [ ] UART.
- [ ] GPIO.
- [ ] PWM.
- [ ] CAN.
- [ ] GPU and NPU diagnostics.

## Milestone 6 — Controlled operations and polish

- [ ] Permission-aware operation framework.
- [ ] Confirmation and risk presentation.
- [ ] Exportable diagnostic reports.
- [ ] Live events and hotplug refresh.
- [ ] Distribution and architecture testing.
- [ ] Documentation and release packaging.

## Prioritization principle

Prefer a small set of reliable, well-integrated workflows over a large collection of shallow command wrappers.

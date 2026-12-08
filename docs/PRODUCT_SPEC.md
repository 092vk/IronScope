# Product Specification

**Version:** 0.1  
**Status:** Initial scope proposal  
**Project stage:** Product definition and technical research

## 1. Product summary

IronScope is a terminal user interface (TUI) for Linux hardware inspection, system diagnostics, and debugging.

It organizes existing Linux information sources and utilities into a consistent, discoverable workflow. It should connect hardware identity, driver information, subsystem state, and relevant logs.

## 2. Target users

- Linux kernel and device-driver developers.
- Embedded Linux and BSP engineers.
- Hardware bring-up and validation engineers.
- Linux system administrators and advanced desktop users.
- Developers who need to inspect system behavior without memorizing every utility.

## 3. Functional areas

### Hardware Explorer

Discover and inspect CPU, memory, USB, PCIe, storage, GPU, NPU/accelerators, audio, Bluetooth, Wi-Fi, Ethernet, thermal, and other enumerated devices.

### Protocol Explorer

Inspect I²C, SPI, UART/serial, GPIO, PWM, CAN, USB, and PCIe interfaces. Expose safe discovery and inspection first; make state-changing or bus transactions explicit.

### Kernel & Drivers

Inspect kernel version/configuration, loaded modules, module parameters, device-driver associations, firmware availability/loading, Device Tree, kernel taint, and relevant subsystem state.

### Logs & Diagnostics

Provide searchable and filterable access to kernel messages, system journal, boot logs, service logs, and device-correlated messages. Support live monitoring where practical.

### Networking

Inspect interfaces, addresses, routes, DNS, Wi-Fi, Ethernet, wireless regulatory state, NetworkManager, firewall state, sockets, and connectivity.

### System Explorer

Inspect processes, services, boot, filesystems, mounts, disk usage, CPU and memory, thermal zones, cooling devices, and power management.

### Developer Tools

Provide contextual entry points to GDB, perf, ftrace, tracefs, debugfs, compiler/build tools, and bootloader-related inspection.

See the individual feature documents for the initial inventory.

## 4. Common interaction model

A subsystem view should consistently provide:

1. Discovery of available devices or resources.
2. A concise status overview.
3. Detailed inspection.
4. Related driver, firmware, and configuration information where available.
5. Relevant logs.
6. Contextual diagnostic actions.
7. Clear indication of the underlying command or kernel interface.

## 5. Cross-cutting capabilities

- Global navigation and search.
- Command palette for discoverable actions.
- Device-aware log filtering.
- Live refresh and event monitoring.
- Copy underlying command.
- Export diagnostic output.
- Permission and capability explanations.
- Detection of available utilities and kernel interfaces.
- Consistent error reporting.

## 6. Platform targets

Initial platform goals:

- Linux distributions including Debian, Ubuntu, and Arch Linux.
- x86_64 and ARM64.
- Desktop systems and embedded development boards.
- Headless systems and SSH sessions.

Distribution-specific behavior must be detected rather than assumed. Not every kernel exposes every interface, and not every distribution installs the same utilities.

## 7. Technical direction

Initial choices for research and prototyping:

- Rust for the application.
- Ratatui for the TUI.
- Crossterm for terminal interaction.
- Serde for structured data.
- TOML for configuration.
- tracing for application diagnostics.

These are provisional until the architecture investigation is complete.

## 8. Safety and permissions

- Prefer read-only inspection.
- Run without root wherever possible.
- Explain when elevated permissions are required.
- Require confirmation for state-changing operations.
- Make potentially disruptive bus transactions and driver operations especially explicit.
- Never imply that a diagnostic result is conclusive when data is missing.
- Display command failures and permission errors rather than silently suppressing them.

## 9. Non-goals

- Building a Linux distribution or desktop environment.
- Replacing existing command-line utilities.
- AI-driven autonomous system modification.
- General-purpose process supervision.
- Automatic performance tuning.
- Hiding the underlying Linux mechanisms from advanced users.

## 10. Definition of success

A user can navigate to a subsystem or device, inspect its state, find relevant logs, and run common diagnostics without needing to remember the exact command syntax or information location.

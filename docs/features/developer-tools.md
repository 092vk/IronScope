# Developer & Debugging Tools

## Purpose

Provide contextual access to established Linux development and debugging tools without attempting to reimplement them.

## Initial feature inventory

### Kernel development
- Kernel release and build metadata.
- Kernel configuration inspection.
- Module inventory.
- Kernel log access.
- Build tool availability.
- Source/build directory hints when discoverable.

### Performance
- Detect perf availability and permissions.
- Provide entry points for CPU profiling and system-wide statistics.
- Explain kernel/perf_event restrictions.
- Avoid launching expensive profiling sessions without explicit user action.

### Tracing
- Detect tracefs and debugfs mounts.
- Inspect available tracing events.
- Show ftrace availability and current tracing state.
- Provide safe read-only event discovery.
- Require explicit confirmation before enabling tracing or changing trace settings.

### Debuggers and build tools
- Detect GDB, GCC, Clang, Make, CMake, and related tools.
- Show versions and availability.
- Provide contextual launch helpers where appropriate.

### Bootloader and embedded workflows
- Read-only U-Boot environment inspection where tools and device configuration permit.
- Inspect boot partitions and boot logs.
- Show Device Tree and overlay information.
- Do not write bootloader environment or flash storage in the initial scope.

## Constraints

Tool availability and permissions vary by distribution and kernel configuration. IronScope should detect capabilities and link to raw tool output.

## Open research questions

- Which tools should be optional integrations versus built-in collectors?
- How should interactive subprocesses be embedded in the TUI?
- How should tracing sessions be bounded and cleaned up after interruption?

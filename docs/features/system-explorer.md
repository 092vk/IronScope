# System Explorer

## Purpose

Provide a compact view of system state and common operational resources.

## Initial feature inventory

### Processes
- Process list and hierarchy.
- PID, command, owner, state and resource usage.
- Search and sort.
- Link process to cgroup and systemd unit where possible.

### Services and systemd
- Unit inventory and status.
- Failed units.
- Dependency and activation information.
- Recent unit logs.
- Start/stop/restart actions only with confirmation.

### Boot
- Boot selection and timestamps.
- Boot duration information.
- Failed services and relevant messages.
- Kernel command line.

### Storage and filesystems
- Block devices and partitions.
- Mount points and filesystem types.
- Capacity and usage.
- Mount options.
- SMART/NVMe health tool availability, without assuming every device supports it.

### Resources
- CPU and memory overview.
- Swap.
- Load and pressure metrics where available.
- Disk and network counters.
- Thermal zones and cooling devices.
- Power and battery information where available.

## Constraints

Process visibility, service control, and hardware telemetry may be permission- or platform-dependent. State-changing service actions should be separate from inspection.

## Open research questions

- Which metrics should be refreshed continuously and at what rate?
- How should the UI avoid excessive polling?
- How should cgroups and systemd units be associated with processes?

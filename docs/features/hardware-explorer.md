# Hardware Explorer

## Purpose

Provide a navigable inventory of hardware visible to the running Linux system, with useful details and direct paths to related drivers, firmware, diagnostics, and logs.

## Initial feature inventory

| Subsystem | Discovery and inspection |
| --- | --- |
| CPU | Model, vendor, topology, online CPUs, frequency and governor where exposed |
| Memory | RAM, swap, memory pressure and NUMA information where available |
| USB | Host controllers, hubs, devices, topology, descriptors, interface drivers |
| PCIe | Devices, hierarchy, vendor/device IDs, bound driver, negotiated link properties |
| GPU | Display/render devices, driver, kernel module, basic capabilities and available telemetry |
| NPU / accelerators | Enumerated accelerator devices, driver, device nodes, runtime/tool availability |
| Storage | Block devices, transport, capacity, partitions, filesystem and health tooling availability |
| Audio | Sound cards, devices, codecs where exposed, active sound services |
| Bluetooth | Controllers, adapter state, firmware and discovered peers when supported |
| Wi-Fi | Wireless interfaces, chipset/driver, radio state, regulatory domain |
| Ethernet | Interfaces, link state, speed/duplex where exposed, driver |
| Thermal | Thermal zones, sensors, cooling devices and trip points where readable |

## Device detail view

A selected device should expose, when available:

- Human-readable identity and kernel identifier.
- Parent/child relationship and topology.
- Bus address or device path.
- Bound driver and module.
- Firmware information.
- Relevant sysfs and procfs attributes.
- Associated kernel and journal messages.
- Available diagnostic actions.
- Source and timestamp for dynamic values.

## Cross-linking

Hardware Explorer should link to the relevant Protocol Explorer, Kernel & Drivers, and Logs & Diagnostics views rather than duplicating their logic.

Examples:
- A USB device links to its USB topology, interface driver, and matching kernel messages.
- A PCIe device links to its upstream bridge, driver, link status, and AER-related messages when present.
- A GPU links to its DRM devices, bound driver, render nodes, and available telemetry sources.

## Constraints

- Hardware may be hidden by firmware, virtualization, device-tree configuration, or kernel configuration.
- Some attributes require elevated privileges.
- Telemetry interfaces vary significantly by driver and platform.
- Do not infer a fault solely from a missing optional attribute.

## Open research questions

- Which discovery sources should be primary for each bus?
- How should device identity be normalized across sysfs and utility output?
- Which telemetry sources are stable enough for a common interface?
- How should hotplug events update the device tree?

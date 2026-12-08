# Kernel & Drivers

## Purpose

Expose the relationship between kernel devices, drivers, modules, firmware, and kernel configuration.

## Initial feature inventory

### Kernel overview
- Running kernel release and build metadata.
- Kernel command line.
- Kernel taint state.
- Loaded configuration availability.
- Boot and runtime kernel messages.

### Modules
- Loaded modules and dependency information.
- Module parameters.
- Module metadata and version.
- Module load/unload availability and restrictions.

### Device-driver relationships
- Device-to-driver association.
- Driver-to-device view where discoverable.
- Binding and unbinding entry points.
- Probe/deferred-probe information where exposed.
- Device state and modalias information.

### Firmware
- Firmware-related kernel messages.
- Firmware class information where available.
- Missing firmware diagnostics.
- Device-specific firmware request failures.

### Device Tree
- Running Device Tree availability.
- Compatible strings, nodes, properties, and status.
- Overlay information where exposed.
- Read-only inspection first; no live overlay mutation in the initial scope.

### Kernel configuration
- Availability of /proc/config.gz or boot/config files.
- Search and inspect configuration symbols.
- Clearly distinguish unavailable configuration from disabled options.

## Safety

Loading/unloading modules, rebinding drivers, and changing kernel parameters can interrupt devices or destabilize a system. Such actions are not part of the read-only baseline and must require explicit confirmation and clear recovery guidance if later implemented.

## Open research questions

- Which data sources are consistent across supported distributions?
- How should driver binding be represented for platform, USB, PCI and I²C devices?
- How should missing kernel configuration be communicated?
- What is the safest way to expose Device Tree data across architectures?

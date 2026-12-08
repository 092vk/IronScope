# Logs & Diagnostics

## Purpose

Provide one place to search, filter, follow, and correlate system messages.

## Initial sources

- Kernel ring buffer and dmesg.
- systemd journal.
- Boot-specific journal entries.
- Unit/service logs.
- Kernel and driver messages.
- Firmware loading messages.
- Optional subsystem-specific logs where available.

## Core features

- Live-follow mode.
- Search by text.
- Severity and priority filters.
- Time range filters.
- Boot selection.
- Unit/service filtering.
- Device and subsystem filtering.
- Copy and export.
- Clear indication of source, timestamp, and priority.

## Device-aware log correlation

A selected device should provide a shortcut to likely related messages.

Correlation may use:
- Kernel device names and sysfs paths.
- Bus identifiers (PCI BDF, USB bus/device path, I²C adapter/address).
- Driver and module names.
- Device modalias and subsystem labels.

Correlation is best-effort. The UI must not imply that every matching message is causally related to the device.

## Diagnostics

A diagnostic view may combine read-only checks and present:
- What was checked.
- The data source or command used.
- The observed result.
- Missing permissions or unavailable tools.
- A cautious interpretation and links to raw output.

## Constraints

Journal access may be restricted by group membership or policy. Kernel log access may be restricted. Some systems do not use systemd. IronScope should detect these conditions and explain them.

## Open research questions

- What is the best portable abstraction over journald and non-systemd logs?
- How should large log streams be bounded and searched?
- How can device correlation avoid excessive false positives?

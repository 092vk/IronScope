# Protocol Explorer

## Purpose

Make Linux communication buses and hardware control interfaces discoverable and easier to inspect.

## Initial feature inventory

### I²C
- Enumerate adapters and identify their parent controllers.
- Show adapter names and capabilities.
- Explain safe device discovery options.
- Provide address and device inspection.
- Offer register read/write workflows only with explicit warnings and confirmation.

### SPI
- Enumerate SPI controllers and registered devices.
- Show bus/chip-select identity and exposed configuration.
- Inspect associated drivers and device nodes.
- Avoid assuming a generic safe scan exists.

### UART / Serial
- Enumerate serial devices.
- Show driver and device identity.
- Inspect current line settings where available.
- Provide an optional serial terminal workflow.
- Make port ownership and permissions visible.

### GPIO
- Enumerate gpiochips and line metadata.
- Show line names, consumers, direction and state when accessible.
- Support safe line inspection.
- Treat line requests and output changes as state-changing operations.
- Prefer the current GPIO character-device interface and detect installed tool/API versions.

### PWM
- Enumerate controllers and channels.
- Inspect period, duty cycle, polarity and enable state where exported.
- Require confirmation for changes.

### CAN
- Enumerate CAN interfaces.
- Show link state, bitrate and controller statistics where available.
- Provide optional traffic inspection using installed tools.
- Make transmit operations explicit.

### USB and PCIe
- Provide bus topology, device identity, configuration and link information.
- Link to Hardware Explorer for device-centric details.

## Safety model

Bus operations can affect physical hardware. Reads are not universally harmless: some devices have read-to-clear registers, address probing can confuse devices, and writes may alter hardware state.

IronScope must:
- Label operation risk.
- Explain the target bus/device/address.
- Require confirmation for writes, output changes, and transmissions.
- Avoid running scans automatically.
- Show the exact operation and result.

## Open research questions

- Which tools and API versions should be supported for each protocol?
- How should libgpiod v1/v2 differences be represented?
- Which operations are portable and which are controller-specific?
- How can bus ownership and concurrent access be detected?

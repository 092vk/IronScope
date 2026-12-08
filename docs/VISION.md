# IronScope Vision

## The problem

Linux is observable and highly configurable, but its operational knowledge is fragmented.

A developer investigating one device may need to move between command-line utilities, kernel messages, systemd journal entries, sysfs, procfs, debugfs, tracefs, configuration files, and distribution-specific tools.

The difficulty is not simply that there are many commands. It is that the operator must know which source is relevant, how to interpret it, and how to connect information across layers.

## The vision

IronScope is a terminal-native workspace that makes Linux system inspection and debugging discoverable.

A user should be able to select a device or subsystem and find the information and diagnostic actions relevant to it without first remembering the exact command, flag, or filesystem path.

## What IronScope should feel like

- Familiar to users of interactive terminal tools such as LazyGit.
- Fast to navigate with the keyboard.
- Useful on a workstation and on a headless embedded board.
- Transparent about the commands and interfaces it uses.
- Helpful when information is unavailable, permission-restricted, or unsupported.
- Safe by default.

## What it is not

IronScope is not a new operating system, a desktop environment, an AI agent, or a replacement for Linux utilities. It is an organized interface over existing Linux capabilities.

## Success criteria

IronScope is successful when a Linux engineer can investigate common hardware and system issues from one place, discover relevant diagnostics, and understand where the displayed information came from.

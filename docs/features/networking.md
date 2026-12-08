# Networking

## Purpose

Bring common Linux network inspection and troubleshooting workflows into one navigable view.

## Initial feature inventory

### Interfaces
- Enumerate links and interface types.
- Show administrative and operational state.
- Show MAC address, MTU, addresses and counters.
- Show driver and bus association where available.

### IP and routing
- IPv4/IPv6 addresses.
- Routing tables and policy rules.
- Neighbor/ARP tables.
- Route lookup and reachability checks.

### Wi-Fi
- Wireless devices and interfaces.
- SSID and connection state where permitted.
- Signal and link information where exposed.
- Regulatory domain.
- Radio block state.
- Driver and firmware messages.
- NetworkManager/wpa_supplicant integration where present.

### Ethernet
- Link state, speed, duplex and negotiated capabilities where available.
- Driver and firmware information.
- Counters and error statistics.

### DNS and connectivity
- Resolver configuration.
- Name resolution tests.
- Gateway reachability.
- Connectivity checks.
- Socket and listening-port inspection.

### Firewall
- Read-only inspection of nftables/iptables state when tools and permissions allow.
- Do not modify rules in the initial baseline.

## Constraints

Network management stacks differ. IronScope should inspect the active stack rather than assume NetworkManager. Some operations may disrupt remote access and must be treated as high risk.

## Open research questions

- How should NetworkManager, systemd-networkd, wpa_supplicant, and unmanaged interfaces be presented consistently?
- Which read-only checks work without root?
- How should remote-session risk be communicated before network changes?

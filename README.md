# Pi-hole + Keepalived

High-availability DNS with two Pi-hole nodes and one shared virtual IP (VIP).

## Example network

| Device | Address |
|---|---|
| Router | `192.168.178.1` |
| Node 1 | `192.168.178.10` |
| Node 2 | `192.168.178.11` |
| DNS VIP | `192.168.178.53` |
| Interface | `eth0` |

Replace these example values with your own.

## Setup

1. Install Pi-hole on both Raspberry Pis.
2. Clone this repository on both nodes.
3. Follow [`docs/setup.md`](docs/setup.md).
4. Set the VIP as the DNS server in your router.

## Failover test

See [`docs/failover-test.md`](docs/failover-test.md).

## Requirements

- Two Raspberry Pi OS / Debian systems
- Pi-hole installed on both nodes
- Both nodes on the same LAN
- A free static IP for the VIP
- UFW and Keepalived

## License

MIT

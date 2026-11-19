# Failover test

Example addresses:

- Node 1: `192.168.178.10`
- Node 2: `192.168.178.11`
- VIP: `192.168.178.53`
- Interface: `eth0`

## 1. Check the active node

```bash
ip addr show dev eth0
```

The active node should have `192.168.178.53`.

## 2. Test failover

Stop Keepalived on Node 1:

```bash
sudo systemctl stop keepalived
```

Node 2 should acquire the VIP within a few seconds.

Check Node 2:

```bash
ip addr show dev eth0
```

Test DNS from a LAN client:

```bash
dig @192.168.178.53 example.com
```

Restore Node 1:

```bash
sudo systemctl start keepalived
```

## 3. Useful commands

```bash
sudo systemctl status keepalived
sudo systemctl status pihole-FTL
sudo journalctl -u keepalived -n 50
sudo ufw status numbered
ip addr show
```

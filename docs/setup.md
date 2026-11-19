# Setup

Examples use:

- Node 1: `192.168.178.10`
- Node 2: `192.168.178.11`
- VIP: `192.168.178.53`
- Interface: `eth0`

Replace the values to match your network.

## 1. Install packages

Run on both nodes:

```bash
sudo apt update
sudo apt install -y keepalived ufw
```

## 2. Install the health check

Run from the repository directory on both nodes:

```bash
sudo install -m 750 scripts/health-check.example.sh /usr/local/sbin/pihole-health-check.sh
```

## 3. Configure Keepalived

Node 1:

```bash
sudo cp config/keepalived/pihole-node-1.keepalived.conf.example /etc/keepalived/keepalived.conf
```

Node 2:

```bash
sudo cp config/keepalived/pihole-node-2.keepalived.conf.example /etc/keepalived/keepalived.conf
```

Edit the configuration on each node:

```bash
sudo nano /etc/keepalived/keepalived.conf
```

Change the interface, VIP and VRRP password. Use the same VRRP password on both nodes (maximum 8 characters).

## 4. Configure UFW

Node 1:

```bash
sudo ufw insert 1 deny in on eth0 to 192.168.178.53
sudo ufw insert 1 allow in on eth0 to 192.168.178.53 port 53 proto tcp
sudo ufw insert 1 allow in on eth0 to 192.168.178.53 port 53 proto udp
sudo ufw insert 1 allow in on eth0 from 192.168.178.11 proto 112
```

Node 2:

```bash
sudo ufw insert 1 deny in on eth0 to 192.168.178.53
sudo ufw insert 1 allow in on eth0 to 192.168.178.53 port 53 proto tcp
sudo ufw insert 1 allow in on eth0 to 192.168.178.53 port 53 proto udp
sudo ufw insert 1 allow in on eth0 from 192.168.178.10 proto 112
```

If UFW is not enabled yet, allow SSH before enabling it:

```bash
sudo ufw allow OpenSSH
sudo ufw enable
```

## 5. Start Keepalived

On both nodes:

```bash
sudo systemctl enable --now keepalived
sudo systemctl status keepalived
```

Check the VIP:

```bash
ip addr show dev eth0
```

## 6. Configure router DNS

Set the router's local DNS server to:

```text
192.168.178.53
```

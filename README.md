# WireGuard VPN Router on a Raspberry Pi

A compact, production-minded network project that turns a Raspberry Pi into a secure, self-hosted WireGuard gateway for home and branch-office environments. It provides remote clients with encrypted access to internal services without relying on a commercial VPN subscription or cloud-managed infrastructure.

> Adapted from production networking work I built for an industrial distributed-systems use case and generalized for public use with permission.

## Project overview

This repository demonstrates a practical, low-cost implementation of a routed WireGuard deployment. The design emphasizes clarity, security, and operational realism rather than abstraction.

### What this project showcases

- Linux networking fundamentals: IP forwarding, interface-based routing, and scoped `iptables` forwarding rules
- WireGuard deployment patterns: server/client configuration, public-key management, and peer onboarding
- Secure-by-default operations: templated configs, secret hygiene, and explicit verification steps
- Systems thinking: the project is documented as a complete workflow, not just a config snippet

### Why it matters

Remote sites and distributed teams often need reliable access to internal resources without exposing services directly to the internet. A Raspberry Pi running WireGuard offers a cost-effective, transparent alternative to managed VPN offerings.

---

## Architecture

```mermaid
flowchart LR
    subgraph remote["Remote clients"]
        C1["Laptop<br/>10.0.2.2"]
        C2["Phone<br/>10.0.2.3"]
    end

    NET(("Internet"))

    subgraph lan["Home / branch LAN — 10.0.0.0/24"]
        R["Router / gateway<br/>10.0.0.1<br/>(forwards UDP 51820 in;<br/>return route 10.0.2.0/24 → Pi)"]
        PI["Raspberry Pi<br/>LAN: 10.0.0.2 · wg0: 10.0.2.1/24<br/>routes the tunnel onto the LAN"]
        D["LAN devices & services"]
    end

    C1 & C2 -- "encrypted UDP/51820" --> NET --> R --> PI
    PI -- "routed — source IP 10.0.2.x preserved" --> D
    D -- "replies via return route" --> R
```

The traffic flow is intentionally simple: a remote client connects to the Pi over WireGuard, the Pi decrypts the tunnel traffic, and forwards it onto the local LAN without rewriting the client's source IP. That preserves attribution and keeps the setup transparent to downstream hosts.

> Routed mode requires one additional static route on the LAN for `10.0.2.0/24` pointing back to the Pi. This is the key trade-off compared with NAT-based designs.

### Conventions used in this guide

| Element | Value | Notes |
| --- | --- | --- |
| Pi hostname | `vpn-router` | Friendly name on the LAN |
| Pi LAN address | `10.0.0.2` | Reserve this as a static or DHCP-reserved IP |
| Router / gateway | `10.0.0.1` | Also used as the DNS server in the templates |
| WireGuard server | `10.0.2.1/32` | Lives on the `wg0` interface |
| VPN subnet | `10.0.2.0/24` | Each client gets a unique `/32` from this range |
| LAN interface | `eth0` | Use `wlan0` if running over Wi-Fi |
| Listen port | `51820/udp` | Standard WireGuard port |

---

## Repository contents

| File | Purpose |
| --- | --- |
| `install_vpn.sh` | Bootstrap script that updates the OS and installs WireGuard dependencies |
| `wg0.conf.example` | Annotated server config template for `/etc/wireguard/wg0.conf` |
| `client.conf.example` | Annotated client config template |
| `99-wireguard-forward.conf` | `sysctl` drop-in that enables IPv4 forwarding |

Copy each `*.example` file to its real name and fill in your own keys and addresses before deployment.

---

## Prerequisites

- A Raspberry Pi or similar single-board Linux device running Raspberry Pi OS or Debian
- Network access to the device over SSH or a keyboard/monitor
- A reserved LAN IP for the Pi on your home or office network
- Administrative access to the upstream router for port forwarding
- `root` or `sudo` access on the Pi

---

## Setup guide

### 1. Install dependencies

On a fresh Raspberry Pi OS install, run the bootstrap script as root:

```bash
sudo ./install_vpn.sh
```

This installs WireGuard, `iptables`, `resolvconf`, and `tcpdump`.

### 2. Generate the server keypair

```bash
wg genkey | tee privatekey | wg pubkey > publickey
chmod 600 privatekey
```

### 3. Configure the server

```bash
cp wg0.conf.example wg0.conf
sudo cp wg0.conf /etc/wireguard/wg0.conf
sudo chmod 600 /etc/wireguard/wg0.conf
```

The example config includes `PostUp` and `PostDown` rules that add and remove interface-scoped `FORWARD` accept rules. This keeps the forwarding path consistent without leaving stale `iptables` rules behind.

### 4. Enable IPv4 forwarding

```bash
sudo cp 99-wireguard-forward.conf /etc/sysctl.d/99-wireguard-forward.conf
sudo sysctl --system
```

Verify the setting:

```bash
sysctl net.ipv4.ip_forward
```

Expected result: `1`.

### 5. Forward the WireGuard port on your router

Forward incoming UDP `51820` to the Pi so remote clients can reach the WireGuard service from the internet. A static public IP or a dynamic DNS hostname is recommended so the client `Endpoint` remains stable.

### 6. Add the return route

Because this setup preserves client source IPs, the LAN needs a route back to the VPN subnet:

```text
10.0.2.0/24 via 10.0.0.2
```

Preferred placement: the gateway/router. This makes the route available to every LAN host and supports full-tunnel internet egress.

### 7. Bring the interface up

```bash
sudo wg-quick up wg0
sudo wg show wg0
sudo systemctl enable wg-quick@wg0
```

> Add at least one `[Peer]` block with a matching `AllowedIPs` value before bringing the interface up.

---

## Client setup

1. Install WireGuard on the client device using the official app for iOS, Android, macOS, Windows, or Linux.
2. Copy `client.conf.example`, generate the client keypair, and populate the client private key, server public key, and public `Endpoint`.
3. Add a matching `[Peer]` block to the server config with the client's public key and a unique `/32` from the VPN subnet.
4. Reload the tunnel and confirm the handshake is active.

---

## Verification

The strongest proof of a correct routed deployment is that LAN hosts see the client's real tunnel IP rather than the Pi's LAN address.

```bash
sudo wg-quick down wg0 && sudo wg-quick up wg0
sysctl net.ipv4.ip_forward
sudo iptables -t nat -L POSTROUTING -n
```

From a connected client, test access to a LAN host such as `curl http://10.0.0.5/` or `ping 10.0.0.5`. If the request hangs, the return route is likely missing or incorrect.

To confirm source preservation on the LAN side, run:

```bash
sudo tcpdump -ni eth0 host 10.0.0.5 and port 80
```

You should see traffic arriving from `10.0.2.x`, not from the Pi's LAN address.

---

## Troubleshooting

- If clients can connect but cannot reach LAN hosts, verify IPv4 forwarding and the `FORWARD` rules.
- If traffic reaches the target host but replies never return, the `10.0.2.0/24` return route is missing.
- If the LAN still sees the Pi's address instead of the client tunnel IP, a masquerade rule is still active and should be removed.
- If you are using Wi-Fi rather than Ethernet, substitute `wlan0` for `eth0` in the config and manual `iptables` commands.
- If there is no handshake, confirm that UDP `51820` is forwarded correctly and that the client `Endpoint` is valid.

---

## Security notes

- Never commit private keys, real endpoints, or client configs. The repository is set up to keep real `*.conf` and key material out of version control.
- Set restrictive permissions on configs and keys with `chmod 600`.
- Prefer split tunneling for most deployments unless all client traffic should be routed through the home network.
- Give each client its own keypair and `/32` and comment each `[Peer]` entry to support auditing and revocation.

---

## License

Released under the [MIT License](LICENSE).

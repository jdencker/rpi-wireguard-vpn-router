# WireGuard VPN Router on a Raspberry Pi

Turn a Raspberry Pi (or any single-board Linux device) into a self-hosted [WireGuard](https://www.wireguard.com) VPN router. Drop it on a home or branch-office network and get a secure, encrypted entry point for remote access and hub-and-spoke overlay networking — on hardware that costs less than a month of most commercial VPN services.

> Adapted from production infrastructure I built for a distributed-systems use case. Generalized and published with permission.

---

## Why this exists

Remote sites often need a secure way to reach an internal network — without exposing services directly to the internet or paying per-seat for a managed VPN. WireGuard makes this possible with a tiny, auditable codebase and modern cryptography, and a Raspberry Pi makes it cheap and low-power enough to leave running unattended at a remote location.

This repo is the minimal, reproducible recipe: a bootstrap script, annotated config templates, and the routing/NAT setup that ties it together.

**What it demonstrates**
- Linux network routing fundamentals — IP forwarding, NAT/`iptables` masquerading, interface lifecycle management
- WireGuard server/client configuration and public-key (PKI) key management
- Secure-by-default repo hygiene: secrets are templated and git-ignored, never committed
- Clear operational docs: setup, verification, and a troubleshooting playbook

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
        R["Router / gateway<br/>10.0.0.1<br/>(forwards UDP 51820)"]
        PI["Raspberry Pi<br/>LAN: 10.0.0.2 · wg0: 10.0.2.1/24<br/>NAT masquerade out eth0"]
        D["LAN devices &amp; services"]
    end

    C1 & C2 -- "encrypted UDP/51820" --> NET --> R --> PI
    PI -- "routed + NAT'd" --> D
    PI -- "full-tunnel egress" --> NET
```

**Packet path:** a remote client wraps its traffic in an encrypted WireGuard tunnel to the server's public endpoint (UDP `51820`). The home/branch router port-forwards that traffic to the Pi. The Pi decrypts it on the `wg0` interface, then NAT-masquerades it out `eth0` onto the LAN — so VPN clients can reach internal devices, and (with a full-tunnel config) route their internet traffic out through the home network too.

### Conventions used in this guide

| Element                | Value             | Notes                                                              |
| ---------------------- | ----------------- | ------------------------------------------------------------------ |
| Pi hostname            | `vpn-router`      | Friendly name on the LAN                                           |
| Pi LAN address         | `10.0.0.2`        | Reserve this as a static/DHCP-reserved IP on your router           |
| Router / gateway       | `10.0.0.1`        | Also used as the DNS server in the templates                       |
| WireGuard server       | `10.0.2.1/32`     | Lives on the `wg0` interface                                       |
| VPN subnet             | `10.0.2.0/24`     | Each client gets a unique `/32` from this range                    |
| LAN interface          | `eth0`            | Use `wlan0` if running over Wi-Fi (see notes below)                |
| Listen port            | `51820/udp`       | WireGuard default                                                  |

> Adjust any of these to your own network. The guide assumes the Pi is wired to the router over Ethernet (`eth0`). To run over Wi-Fi, swap `eth0` for `wlan0` in `wg0.conf` and confirm the interface is connected (`ip a`) before applying routing changes.

---

## Repository contents

| File                  | Purpose                                                              |
| --------------------- | ------------------------------------------------------------------- |
| `install_vpn.sh`      | Bootstrap script: updates the OS and installs WireGuard + deps       |
| `wg0.conf.example`    | Annotated server config template (`→ /etc/wireguard/wg0.conf`)       |
| `client.conf.example` | Annotated client config template                                     |

Copy each `*.example` to its real filename and fill in your keys. The real `wg0.conf` and `client.conf` are git-ignored so secrets can't be committed by accident.

---

## Prerequisites

- A Raspberry Pi (or similar SBC) running a fresh Raspberry Pi OS / Debian install, reachable over SSH or with a keyboard/monitor
- The Pi wired to your router (recommended) and given a reserved LAN IP
- Administrative access to your router to set up port forwarding
- `root`/`sudo` on the Pi

---

## Server setup

### 1. Install dependencies

On a fresh Raspberry Pi OS install, run the bootstrap script as root. It updates the system and installs WireGuard, `iptables`, `resolvconf`, and `tcpdump` (used for verification):

```bash
sudo ./install_vpn.sh
```

### 2. Generate the server keypair

```bash
wg genkey | tee privatekey | wg pubkey > publickey
chmod 600 privatekey
```

- `wg genkey` creates a new private key.
- `tee privatekey` saves it to `privatekey`.
- `wg pubkey` derives the matching public key and writes it to `publickey`.

### 3. Configure the server

```bash
cp wg0.conf.example wg0.conf      # then fill in your keys, subnet, and interface
sudo cp wg0.conf /etc/wireguard/wg0.conf
sudo chmod 600 /etc/wireguard/wg0.conf
```

The template's `PostUp`/`PostDown` rules bring the NAT masquerade up and down **with the interface**, so routing is enabled exactly when the tunnel is and no stale `iptables` rules linger after a restart.

### 4. Enable IPv4 forwarding

The Pi must forward packets between interfaces to act as a router. Edit `/etc/sysctl.conf` and uncomment (or add):

```
net.ipv4.ip_forward=1
```

Apply it without rebooting:

```bash
sudo sysctl -p
```

### 5. Forward the WireGuard port on your router

On your router, forward incoming **UDP `51820`** to the Pi's WireGuard server address (`10.0.2.1` in this guide). This is what lets remote clients reach the tunnel from the internet. A static public IP or a dynamic-DNS hostname on the WAN side is recommended so clients' `Endpoint` stays valid.

### 6. Bring up the interface

```bash
sudo wg-quick up wg0
sudo wg show wg0                       # verify the interface is listening
sudo systemctl enable wg-quick@wg0     # start automatically on boot
```

> Add at least one `[Peer]` block (with its `AllowedIPs`) before bringing the interface up.

---

## Client setup

1. **Install WireGuard** on the client. Official apps are available for iOS, Android, macOS, Windows, and Linux from the [WireGuard website](https://www.wireguard.com/install/) — they provide a clean UI and handle key generation for you.
2. **Create a tunnel** from `client.conf.example`: copy it, generate the client's keypair, and fill in the client private key, the server's public key, and the server's public `Endpoint`.
3. **Register the client on the server** by adding a matching `[Peer]` block to `wg0.conf` with the client's *public* key and a unique `/32` from the VPN subnet, then reload (`sudo wg-quick down wg0 && sudo wg-quick up wg0`).
4. **Activate the tunnel.** A populated `Latest handshake` field and a comparable amount of data sent/received means the connection is live.

---

## Verification

```bash
# On the server — watch for the client's traffic leaving via eth0:
sudo tcpdump -i eth0 host 8.8.8.8

# On a connected client — generate traffic:
ping 8.8.8.8
```

Seeing the pings on `eth0` confirms the server is decrypting tunnel traffic and routing it onto the LAN correctly.

---

## Troubleshooting

**Traffic flows on `wg0` but the client gets no connectivity → NAT isn't active.**
The masquerade rule is normally set by `PostUp`. Confirm the interface is up (`sudo wg show wg0`) and list the rules:

```bash
sudo iptables -t nat --list POSTROUTING
```

If the chain is empty, add the rule manually:

```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

**Running over Wi-Fi instead of Ethernet.**
Replace `eth0` with `wlan0` everywhere it appears (`wg0.conf` and any manual `iptables` commands). Confirm the interface is connected first with `ip a` or `ifconfig`.

**No handshake.**
Check that the router is forwarding UDP `51820` to the Pi, that the client's `Endpoint` points at the correct public IP/hostname, and that the public IP hasn't changed (use DDNS if it does).

---

## Security notes

- **Never commit private keys, real endpoints, or client configs.** The `.gitignore` blocks the real `*.conf` and any `*privatekey*`/`*.key` files — keep it that way.
- Set strict permissions on every config and key: `chmod 600`.
- Prefer **split tunneling** (narrow `AllowedIPs`) over full tunnel unless you specifically want all client traffic routed through the home network.
- Give each client its own keypair and `/32`, and comment each `[Peer]` with the user/device so access is easy to audit and revoke.

---

## License

Released under the [MIT License](LICENSE).

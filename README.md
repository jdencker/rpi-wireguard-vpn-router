# WireGuard VPN Router on a Raspberry Pi

Turn a Raspberry Pi (or any single-board Linux device) into a self-hosted [WireGuard](https://www.wireguard.com) VPN router. Drop it on a home or branch-office network and get a secure, encrypted entry point for remote access and hub-and-spoke overlay networking — on hardware that costs less than a month of most commercial VPN services.

> Adapted from production infrastructure I built for a distributed-systems use case. Generalized and published with permission.

---

## Why this exists

Remote sites often need a secure way to reach an internal network — without exposing services directly to the internet or paying per-seat for a managed VPN. WireGuard makes this possible with a tiny, auditable codebase and modern cryptography, and a Raspberry Pi makes it cheap and low-power enough to leave running unattended at a remote location.

This repo is the minimal, reproducible recipe: a bootstrap script, annotated config templates, and the routing setup that ties it together.

**What it demonstrates**
- Linux network routing fundamentals — IP forwarding, source-preserving (no-NAT) routing with scoped `iptables` FORWARD rules, static return routes, interface lifecycle management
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
        R["Router / gateway<br/>10.0.0.1<br/>(forwards UDP 51820 in;<br/>return route 10.0.2.0/24 → Pi)"]
        PI["Raspberry Pi<br/>LAN: 10.0.0.2 · wg0: 10.0.2.1/24<br/>routes the tunnel onto the LAN"]
        D["LAN devices &amp; services"]
    end

    C1 & C2 -- "encrypted UDP/51820" --> NET --> R --> PI
    PI -- "routed — source IP 10.0.2.x preserved" --> D
    D -- "replies via return route" --> R
```

**Packet path:** a remote client wraps its traffic in an encrypted WireGuard tunnel to the server's public endpoint (UDP `51820`). The home/branch router port-forwards that traffic to the Pi, which decrypts it on the `wg0` interface and **routes** it onto the LAN — *without* rewriting the source address. LAN hosts therefore see each client's real tunnel IP (`10.0.2.x`) instead of the Pi's, so traffic stays attributable to a specific peer.

Because the packets keep their `10.0.2.x` source, the LAN needs to know how to reply: add a **return route** for `10.0.2.0/24` pointing back at the Pi (see [Add the return route](#6-add-the-return-route)). That one static route is the price of source-preserving routing.

> **Routed vs. NAT.** NAT (an `iptables` masquerade rule) needs zero return-path config, but it rewrites every client's source IP to the Pi's own LAN address — so downstream hosts see one IP for the whole VPN and per-device attribution is impossible. This guide uses **routed mode** to keep source IPs honest; choose NAT instead only if attribution doesn't matter and you'd rather skip the return route. Note that **full-tunnel internet egress** still works in routed mode (the gateway NATs the LAN to the WAN as usual), provided the return route lives on the **gateway** so it can deliver replies back to the Pi.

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
| `install_vpn.sh`               | Bootstrap script: updates the OS and installs WireGuard + deps       |
| `wg0.conf.example`             | Annotated server config template (`→ /etc/wireguard/wg0.conf`)       |
| `client.conf.example`          | Annotated client config template                                     |
| `99-wireguard-forward.conf`    | sysctl drop-in enabling IPv4 forwarding (`→ /etc/sysctl.d/`)         |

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

The template's `PostUp`/`PostDown` rules add and remove scoped `FORWARD`-chain accept rules **with the interface**, so forwarding between `wg0` and `eth0` is enabled exactly when the tunnel is and no stale `iptables` rules linger after a restart. They do **not** NAT — packets keep their `10.0.2.x` source address, which is what makes the return route in step 6 necessary.

### 4. Enable IPv4 forwarding

The Pi must forward packets between interfaces to act as a router. Install the bundled drop-in (or add the line to `/etc/sysctl.conf` yourself):

```bash
sudo cp 99-wireguard-forward.conf /etc/sysctl.d/99-wireguard-forward.conf
sudo sysctl --system
```

Confirm it took effect (expect `1`):

```bash
sysctl net.ipv4.ip_forward
```

### 5. Forward the WireGuard port on your router

On your router, forward incoming **UDP `51820`** to the Pi's WireGuard server address (`10.0.2.1` in this guide). This is what lets remote clients reach the tunnel from the internet. A static public IP or a dynamic-DNS hostname on the WAN side is recommended so clients' `Endpoint` stays valid.

### 6. Add the return route

Routed mode preserves client source IPs (`10.0.2.x`), but LAN hosts have no route for that subnet — their replies fall through to the default gateway and die. Add **one** more-specific route for `10.0.2.0/24` that points back at the Pi's LAN IP (`10.0.0.2` in this guide). Where it goes depends on your topology:

- **Recommended — on the gateway/router** (works for *every* LAN host, and is the only option that supports full-tunnel internet egress). Add a static route in the router's admin UI/CLI:

  ```
  10.0.2.0/24  via  10.0.0.2
  ```

  Router static routes persist across reboots by default.

- **On a single LAN host**, only if that host shares the Pi's subnet and is the only thing VPN clients need to reach:

  ```bash
  sudo ip route add 10.0.2.0/24 via 10.0.0.2
  ```

  A bare `ip route add` is wiped on reboot — persist it via your host's network manager (netplan / systemd-networkd / NetworkManager static route, or a `systemd` one-shot that runs the command at boot).

### 7. Bring up the interface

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

The whole point of routed mode is that LAN hosts see the client's real IP — so verify that, not just connectivity.

```bash
# 1. Reload the tunnel
sudo wg-quick down wg0 && sudo wg-quick up wg0

# 2. Confirm forwarding is on (expect: net.ipv4.ip_forward = 1)
sysctl net.ipv4.ip_forward

# 3. Confirm NAT is gone (expect: no MASQUERADE rule in the chain)
sudo iptables -t nat -L POSTROUTING -n
```

**Connectivity (proves the return route).** From a connected client, reach a LAN host — e.g. `curl http://10.0.0.5/` (or `ping 10.0.0.5`). It must return. A hang or timeout means the return route from step 6 is missing or wrong: the request goes out but nothing comes back.

**Source IP (proves NAT is really off).** On the LAN host you just hit, watch the source address while the client generates traffic:

```bash
sudo tcpdump -ni eth0 host 10.0.0.5 and port 80
```

The source must read `10.0.2.x` (the client's tunnel IP) — **not** the Pi's LAN address. If you still see the Pi's IP, a MASQUERADE rule is still in effect (check step 3 and the Troubleshooting note below).

---

## Troubleshooting

**Client connects but can't reach LAN hosts at all → forwarding or the FORWARD rule is missing.**
Confirm forwarding is on (`sysctl net.ipv4.ip_forward` → `1`) and that the interface's accept rules are present (`PostUp` sets them):

```bash
sudo iptables -L FORWARD -n -v | grep -E 'wg0|eth0'
```

If they're absent, the tunnel may be down (`sudo wg show wg0`) — reload it, or add them manually:

```bash
sudo iptables -A FORWARD -i wg0 -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o wg0 -j ACCEPT
```

**Requests reach a LAN host but replies never come back / `curl` hangs → the return route is missing.**
The destination is replying to `10.0.2.x` and has no route for it. Add the `10.0.2.0/24` route (see [step 6](#6-add-the-return-route)) on the gateway (preferred) or the host, and make it persist across reboots.

**A LAN host still sees the Pi's IP instead of `10.0.2.x` → a MASQUERADE rule is still active.**
Routed mode must not NAT. List and remove any leftover masquerade rule:

```bash
sudo iptables -t nat -L POSTROUTING -n
sudo iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE   # repeat until none remain
```

Then reload the tunnel so only the template's `FORWARD` rules apply.

**Running over Wi-Fi instead of Ethernet.**
Replace `eth0` with `wlan0` everywhere it appears (`wg0.conf` and any manual `iptables` commands). Confirm the interface is connected first with `ip a` or `ifconfig`.

**No handshake.**
Check that the router is forwarding UDP `51820` to the Pi, that the client's `Endpoint` points at the correct public IP/hostname, and that the public IP hasn't changed.

---

## Security notes

- **Never commit private keys, real endpoints, or client configs.** The `.gitignore` blocks the real `*.conf` and any `*privatekey*`/`*.key` files — keep it that way.
- Set strict permissions on every config and key: `chmod 600`.
- Prefer **split tunneling** (narrow `AllowedIPs`) over full tunnel unless you specifically want all client traffic routed through the home network.
- Give each client its own keypair and `/32`, and comment each `[Peer]` with the user/device so access is easy to audit and revoke.
- Routed mode makes VPN clients reachable *from* the LAN (the `eth0 → wg0` accept rule allows the return path). This is intended — it's what lets replies flow — but it also means LAN hosts can initiate connections to `10.0.2.x`. Tighten the `FORWARD` rules (e.g. add `-m conntrack --ctstate ESTABLISHED,RELATED` on the `eth0 → wg0` direction) if you want replies only, not LAN-initiated sessions.

---

## License

Released under the [MIT License](LICENSE).

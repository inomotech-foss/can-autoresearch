# Edge device

Everything in this folder runs **on the edge device** — CAN capture, the
reverse-engineering loop, the MCP server, and on-device LLM workflows.

The project is edge-device-agnostic, but the **reference hardware** used during
development is an **AutoPi TMU CM4** (a Raspberry Pi Compute Module 4 telematics unit /
OBD-II / CAN-bus dongle). The setup below documents that reference device.

📷 Photo of the reference device:
<https://autopi-my.sharepoint.com/:u:/g/personal/malte_autopi_io/IQB6-f9Kw0u0SIHsAKGig3BeAZ8X2IXHZigviJNyhLEU9yk?e=XbG6t8>

<!-- TODO: document the minimum requirements a *generic* edge device must meet
     (SocketCAN interface, arm64-capable kernel, etc.) so non-AutoPi devices are covered. -->

## Hardware (reference: AutoPi TMU CM4)

| Interface     | Hardware                                              | Notes                               |
|---------------|-------------------------------------------------------|-------------------------------------|
| `can0`,`can1` | 2× on-board **MCP2518FD** CAN-FD controllers          | Microchip `mcp251xfd` driver, on SPI (`spi0.0` / `spi0.1`), 40 MHz oscillator. Pure **SocketCAN** — the AutoPi software stack is not required. |
| `can2`        | optional external **PEAK PCAN-USB** dongle            | `peak_usb` driver, **classic CAN only (not CAN-FD)**. USB-attached → disappears when unplugged and its index can renumber; only `can0`/`can1` are guaranteed present. |
| `i2c-1`       | **SPM** power MCU                                      | Gates 5 V; expects a periodic I2C heartbeat or it cuts power. See *Power* below. |

### Power (SPM)

A separate power MCU (**SPM**) gates the 5 V rail and expects a periodic **I2C
heartbeat** (read 2 bytes from register `0x00`; reply = value + CRC8, polynomial
`0x2F`) or it cuts power on a boot/heartbeat timeout. On the bench a **FORCE-5V jumper**
can bypass power gating — **remove it before vehicle use** (battery-drain risk).

<!-- TODO: add the heartbeat helper script / how the heartbeat is sent in practice. -->

## Platform / OS

The reference device runs a **hybrid** configuration:

- **Host:** AutoPi image based on Raspberry Pi OS (Raspbian) **Bullseye**, with a
  **32-bit (armhf) userland**, Salt-managed.
- **Kernel:** **64-bit** (`aarch64`, `6.1.21-v8+`).

On the CM4 (BCM2711), recent Raspberry Pi firmware **defaults to a 64-bit kernel**, so
`kernel8.img` boots even with no `arm_64bit` line in `config.txt`. The 64-bit kernel
can execute arm64 binaries natively — but the armhf userland has **no arm64 dynamic
loader** (`/lib/ld-linux-aarch64.so.1` is absent), so the host itself cannot run arm64
binaries.

> `config.txt` is Salt-managed; verify `uname -m == aarch64` after any platform update.

## arm64 container

To run modern arm64 tooling (this project, recent Debian packages, on-device LLM
tools) the host can't execute, the work happens inside an **arm64 Debian Bookworm
container** (systemd-nspawn) at `/opt/arm64`:

- Built with `debootstrap --arch=arm64 bookworm`.
- Run via a thin `systemd-nspawn` wrapper as a non-root user with passwordless sudo.
- **Ephemeral / on-demand** — a fresh instance per launch; nothing autostarts.
- Binds the whole host filesystem (`/:/host`) and the I2C device, and **shares the
  host network namespace** (so it sees the same `can*` / `wlan0` / … interfaces).
- Granted **`CAP_NET_ADMIN`** (bring CAN interfaces up) and **`CAP_SYS_MODULE`** (load
  drivers such as `peak_usb`).

Launch wrapper:

```bash
#!/bin/bash
sudo systemd-nspawn \
  -D /opt/arm64 \
  -u claude \
  --bind=/:/host \
  --bind=/dev/i2c-1 \
  --capability=CAP_NET_ADMIN,CAP_SYS_MODULE \
  --property="DeviceAllow=/dev/i2c-1 rwm" \
  "$@"
```

<!-- TODO: add the container build/bootstrap script (debootstrap + user + tooling). -->

## CAN bus — quick start

Bring an interface up (needs `CAP_NET_ADMIN`):

```bash
# classic CAN
sudo ip link set can0 up type can bitrate 500000

# CAN-FD (on-board can0 / can1 only)
sudo ip link set can0 up type can bitrate 500000 dbitrate 2000000 fd on
```

Passive sniffing coexists with whatever else is on the bus:

```bash
candump can0
```

Recommended toolchain (inside the arm64 container):

```bash
sudo apt install -y can-utils          # candump, cansend, cangen, canbusload
pip install python-can cantools        # cantools = DBC decode; python-can = scripting
pip install can-isotp python-OBD       # ISO-TP (ISO 15765) + OBD-II
```

OBD-II rides ISO-TP (ISO 15765) over CAN — no AutoPi software stack required.

## Code

<!-- TODO: migrate capture / reverse-engineering loop / validation code here. -->
<!-- TODO: migrate the MCP server here. -->
_Not yet migrated — see the project root README for status._

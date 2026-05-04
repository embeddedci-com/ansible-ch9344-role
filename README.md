# Ansible Role: CH9344

Installs the WCH CH9344 USB-serial kernel module on Debian-family systems and
optionally creates stable `/dev` aliases for CH9344 UART channels.

## Requirements

- Debian or Ubuntu target host.
- Root privileges through `become: true`.
- Kernel headers for the running kernel. By default the role installs
  `linux-headers-{{ ansible_kernel }}`, which is equivalent to
  `linux-headers-$(uname -r)` on the target host.
- Network access from the target host to clone
  `https://github.com/WCHSoftGroup/ch9344ser_linux.git`.

To install the same headers package manually with `apt-get`:

```bash
sudo apt-get update
sudo apt-get install "linux-headers-$(uname -r)"
```

After installation, the header trees are under `/usr/src/`, for example
`/usr/src/linux-headers-$(uname -r)/`. The kernel build symlink for the running
kernel is usually `/lib/modules/$(uname -r)/build`.

On Raspberry Pi OS, you can also discover Raspberry Pi header packages with:

```bash
apt-cache search '^linux-headers-rpi'
```

The role installs `ch9344.ko` for the currently running kernel. Re-run the role
after kernel upgrades unless you pin kernel packages or add your own DKMS flow.

## Finding USB IDs

The persistent tty rule matches the CH9344 by USB vendor ID and product ID.
The defaults are `1a86` and `55d9`.

With the CH9344 connected, list USB devices:

```bash
lsusb
```

Look for a line like:

```text
Bus 001 Device 004: ID 1a86:55d9 QinHeng Electronics ...
```

In that example, `1a86` is the vendor ID and `55d9` is the product ID.

If the tty device already exists, you can also inspect it with `udevadm`:

```bash
udevadm info -a -n /dev/ttyCH9344USB0 | grep -E 'idVendor|idProduct'
```

Use the returned values for `ch9344_persistent_tty_vendor_id` and
`ch9344_persistent_tty_product_id` only if your hardware differs from the
defaults.

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ch9344_serial_enabled` | `true` | Build, install, and load the CH9344 kernel module. |
| `ch9344_repo_url` | `https://github.com/WCHSoftGroup/ch9344ser_linux.git` | Upstream CH9344 driver repository. |
| `ch9344_clone_dir` | `/usr/local/src/ch9344ser_linux` | Target clone directory on the managed host. |
| `ch9344_repo_version` | `main` | Git branch, tag, or commit to install. Pin this in production if you need reproducible builds. |
| `ch9344_kernel_headers_package` | `linux-headers-{{ ansible_kernel }}` | Package used to install kernel headers. Override this if your distribution uses a meta-package such as `linux-headers-rpi-v8`. |
| `ch9344_persistent_tty_enabled` | `true` | Install udev stable aliases for CH9344 tty devices. |
| `ch9344_persistent_tty_prefix` | `ttyCH9344PERSIST` | Alias prefix; creates `/dev/<prefix>0..7` by default. |
| `ch9344_persistent_tty_channel_count` | `8` | Number of channels on the CH9344 device. |
| `ch9344_persistent_tty_vendor_id` | `1a86` | USB vendor ID match for the udev rule. |
| `ch9344_persistent_tty_product_id` | `55d9` | USB product ID match for the udev rule. |

## Example Playbook

```yaml
---
- name: Install CH9344 support
  hosts: hardware_agents
  become: true
  roles:
    - ch9344
```

## Install From Git

Add the role to `requirements.yml`:

```yaml
---
roles:
  - name: ch9344
    src: https://github.com/embeddedci-com/ansible-ch9344-role.git
    scm: git
    version: main
```

Install it:

```bash
ansible-galaxy role install -r requirements.yml -p .ansible/roles
```

## License

MIT

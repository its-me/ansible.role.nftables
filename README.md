# ansible role nftables

Manages an nftables firewall on Debian.

## What it does

- Installs `nftables` through the `apt` role.
- Writes `/etc/nftables.conf` with a single `inet` table, checked with `nft -c` before it's saved, and reloads the `nftables` service after a change while `nftables_enabled` is on, which loads the file with `nft -f`.
- Replaces only its own table: the file deletes and recreates it instead of flushing the whole ruleset, so the tables of other tools, such as Docker, stay in place.
- Enables and starts the `nftables` service, which loads the file at boot, with `nftables_enabled` on; otherwise disables and stops it, which is the default. Stopping the service flushes the whole ruleset.

The input chain accepts established and related connections, loopback, ICMP and ICMPv6, then the ports and rules given; everything else gets the chain policy.

## Requirements

- `apt` role

## Variables

| Variable | Default | Description |
|---|---|---|
| `nftables_enabled` | `false` | Enable and start the service and reload it after a change; otherwise disable and stop it |
| `nftables_packages` | `['nftables']` | Packages to install |
| `nftables_config_file` | `/etc/nftables.conf` | Configuration file |
| `nftables_table` | `filter` | Name of the `inet` table |
| `nftables_input_policy` | `drop` | Policy of the input chain |
| `nftables_forward_policy` | `drop` | Policy of the forward chain |
| `nftables_output_policy` | `accept` | Policy of the output chain |
| `nftables_tcp_ports` | `['{{ ansible_port \| default(22) }}']` | TCP ports and ranges accepted in the input chain |
| `nftables_udp_ports` | `[]` | UDP ports and ranges accepted in the input chain |
| `nftables_input_rules` | `[]` | Extra rules appended to the input chain |
| `nftables_forward_rules` | `[]` | Extra rules appended to the forward chain |
| `nftables_output_rules` | `[]` | Extra rules appended to the output chain |

The default TCP port is the SSH port Ansible connects to, so the firewall doesn't lock Ansible out. Setting `nftables_tcp_ports` replaces it: keep the SSH port in the list.

The forward policy `drop` blocks routed traffic, including the traffic of Docker containers; set it to `accept` or add forward rules on such hosts.

## Usage

```yaml
nftables_enabled: true

nftables_tcp_ports:
  - 22
  - 80
  - 443
  - 8000-8100

nftables_input_rules:
  - tcp dport 9100 ip saddr 10.0.0.0/8 accept
```

## Tags

| Tag | Tasks |
|---|---|
| `nftables` | All tasks |
| `packages` | Package installation |
| `config` | Configuration |
| `service` | Service |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container with only the `NET_ADMIN` capability, which `nft` needs to check and load rules in the network namespace of the container. The container has no systemd, so the scenario skips the `service` tag and leaves `nftables_enabled` off. It checks that a second run changes nothing, then loads the file with `nft -f` as the service does and verifies the file and the loaded ruleset, including that a table of another tool stays in place:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)

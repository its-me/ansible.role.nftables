# ansible role nftables

Manages an nftables firewall on Debian.

## What it does

- Installs `nftables` through the `apt` role.
- Writes `/etc/nftables.conf` with a single `inet` table, checked with `nft -c` before it's saved, and reloads the `nftables` service after a change while `nftables_enabled` is on, which loads the file with `nft -f`.
- Flushes the whole ruleset before loading its table, like the Debian default configuration. With `nftables_keep_other_tables` on, replaces only its own table instead: the file deletes and recreates it, so the tables of other tools, such as Docker, stay in place.
- Enables and starts the `nftables` service, which loads the file at boot; with `nftables_enabled` off, disables and stops it instead. Stopping the service flushes the whole ruleset.

The input chain accepts established and related connections, loopback, ICMP and ICMPv6, then the ports and rules given; everything else gets the chain policy.

Every rule the role writes has a counter, and each chain ends with a counter rule commented with its policy, which counts the packets left to the policy. `nft list ruleset` shows the packets and bytes of each; a reload of the file resets them to zero. Rules in `nftables_input_rules` and the other rule lists are written as given: add `counter` to them where wanted, such as `tcp dport 8000-8100 ip saddr 10.0.0.0/8 counter accept`.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `nftables_enabled` | `true` | Enable and start the service and reload it after a change; otherwise disable and stop it |
| `nftables_packages` | `['nftables']` | Packages to install |
| `nftables_config_file` | `/etc/nftables.conf` | Configuration file |
| `nftables_table` | `filter` | Name of the `inet` table |
| `nftables_keep_other_tables` | `false` | Replace only `nftables_table` instead of flushing the whole ruleset, see below |
| `nftables_input_policy` | `drop` | Policy of the input chain |
| `nftables_forward_policy` | `drop` | Policy of the forward chain |
| `nftables_output_policy` | `accept` | Policy of the output chain |
| `nftables_ssh_port` | `{{ ansible_port \| default(22) }}` | SSH port accepted before the other ports, with the comment `ssh`; `null` leaves it out |
| `nftables_tcp_ports` | `[]` | TCP ports and ranges accepted in the input chain |
| `nftables_udp_ports` | `[]` | UDP ports and ranges accepted in the input chain |
| `nftables_input_rules` | `[]` | Extra rules appended to the input chain |
| `nftables_forward_rules` | `[]` | Extra rules appended to the forward chain |
| `nftables_output_rules` | `[]` | Extra rules appended to the output chain |

Each port gets its own rule. An item is a port, a range such as `8000-8100`, or a mapping of a port to its comment, which the rule carries and `nft list ruleset` shows:

```yaml
nftables_tcp_ports:
  - 80: http
  - 443
  - 9000-9100: range
```

```
tcp dport 80 counter accept comment "http"
tcp dport 443 counter accept
tcp dport 9000-9100 counter accept comment "range"
```

Keep the space after the colon: `- 80:http` is a port named `80:http`, which `nft -c` rejects. Rules in `nftables_input_rules` and the other rule lists take a comment written into the rule.

`nftables_ssh_port` defaults to the SSH port Ansible connects to and is separate from `nftables_tcp_ports`, so setting the ports doesn't lock Ansible out.

`nftables_keep_other_tables` decides who owns the ruleset:

- Off, the default: the file owns the whole ruleset. Every load starts with `flush ruleset`, so rules added by hand or by other tools are removed and the host ends up with exactly the rules of the file.
- On: the file owns only `nftables_table`, which it deletes and recreates. Turn it on where other tools add their own tables, such as Docker, libvirt or fail2ban, so loading the file doesn't remove their rules. Their chains still see the traffic: a packet dropped by any table is dropped.

The forward policy `drop` blocks routed traffic, including the traffic of Docker containers; on such hosts, set it to `accept` or add forward rules, besides turning `nftables_keep_other_tables` on.

## Usage

```yaml
nftables_tcp_ports:
  - 80: http
  - 443: https
  - 8000-8100

nftables_input_rules:
  - tcp dport 9100 ip saddr 10.0.0.0/8 accept comment "node exporter"
```

## Tags

| Tag | Tasks |
|---|---|
| `nftables` | All tasks |
| `packages` | Package installation |
| `config` | Configuration |
| `service` | Service |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container with only the `NET_ADMIN` capability, which `nft` needs to check and load rules in the network namespace of the container. The container has no systemd, so the scenario skips the `service` tag and turns `nftables_enabled` off. It checks that a second run changes nothing, then loads the file with `nft -f` as the service does and verifies the file and the loaded ruleset, including that the default flush removes a table of another tool:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)

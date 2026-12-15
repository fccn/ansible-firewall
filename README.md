Ansible firewall
=========

This ansible role permit to install and manage the firewall using iptables.

Requirements
------------

Any. The role supports CentOS, Debian and Ubuntu servers.

Role Variables
--------------

The role does not define any allow rules by default: it accepts the loopback, established connections and ICMP (rate limited), and drops every other new connection. Define in the inventory the rules that accept the new connections of each host, see the example below. The rules in firewall_specific_rules are also rate limited, see firewall_syn_flood_limit.

**Set at least the rule that accepts SSH from your management networks before the first
run, otherwise the host drops your SSH connections.**

### Rules

Each variable is a list of rules, written as they are into the rules file. A rule has the
syntax of the `iptables` command, without the `iptables` in front, e.g.
`-A INPUT -s 192.0.2.10 -j ACCEPT`.

Each list comes in two variables: `firewall_<name>` for IPv4 and `firewall_6_<name>` for
IPv6, e.g. `firewall_monitoring_rules` and `firewall_6_monitoring_rules`. The IPv4 rules go
to `/etc/iptables/rules.v4` (`/etc/sysconfig/iptables` on RedHat), the IPv6 rules to
`/etc/iptables/rules.v6` (`/etc/sysconfig/ip6tables`). All of them default to `[]`.

The rules files are written in this order:

1. loopback and established connections, always accepted
2. `firewall_block_rules`
3. `firewall_servers_rules`, `firewall_management_rules`, `firewall_monitoring_rules`, `firewall_backups_rules`
4. ICMP and SYN flood checks, see `firewall_syn_flood_limit`
5. `firewall_specific_rules`
6. log and drop the rest, then `COMMIT`
7. `firewall_additional_rules`

The rules before the flood checks (2 and 3) are never limited by them, so a flood of public
connections can't make the host drop your own servers, management or monitoring.

| IPv4 | IPv6 | What goes in it | Example |
|---|---|---|---|
| `firewall_block_rules` | - | Sources to drop before anything is accepted, e.g. an abusive network. IPv4 only | `-A INPUT -s 203.0.113.0/24 -j DROP -m comment --comment "Abusive network"` |
| `firewall_servers_rules` | `firewall_6_servers_rules` | Your own servers, that talk to each other on any port | `-A INPUT -m iprange --src-range 10.0.0.1-10.0.0.254 -j ACCEPT -m comment --comment "Private network"` |
| `firewall_management_rules` | `firewall_6_management_rules` | Access of the administrators, at least SSH from the management networks | `-A INPUT -s 192.0.2.0/24 -p tcp -m tcp --dport 22 -m state --state NEW -j ACCEPT -m comment --comment "SSH from CORP"` |
| `firewall_monitoring_rules` | `firewall_6_monitoring_rules` | Monitoring servers, e.g. Icinga, Cacti, SNMP | `-A INPUT -s 192.0.2.10 -j ACCEPT -m comment --comment "MONITORING icinga"` |
| `firewall_backups_rules` | `firewall_6_backups_rules` | Backup servers, e.g. the Bacula director to the file daemon port | `-A INPUT -s 192.0.2.20 -m state --state NEW -m tcp -p tcp --dport 9102 -j ACCEPT -m comment --comment "BACKUPS"` |
| `firewall_specific_rules` | `firewall_6_specific_rules` | The services of the host open to everyone, limited by the flood checks. Usually set per group of hosts | `-A INPUT -p tcp -m tcp --dport 443 -m state --state NEW -j ACCEPT -m comment --comment "HTTPS"` |
| `firewall_additional_rules` | `firewall_6_additional_rules` | Other tables, written after the `COMMIT` of the filter table. Each table needs its own `*table` header and `COMMIT` | `*nat`, `-A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 8080`, `COMMIT` |

### Behaviour

| Variable | Default | Description |
|---|---|---|
| `firewall_syn_flood_limit` | `200` | New TCP connections per second, and burst, accepted from the sources not accepted before the flood checks. IPv4 and IPv6 each. The rest are dropped and logged with the `DROP-SYN-FLOOD:` prefix. ICMP is limited to 10/s with a burst of 100, logged as `DROP-ICMP-FLOOD:` |
| `firewall_public_network` | `""` | Regex matched against the IPv4 addresses of the host (`ansible_facts.all_ipv4_addresses`), e.g. `"(203.0.113.*)\|(198.51.100.*)"`. Empty: every host gets the firewall. On the hosts that don't match, the iptables service is stopped and disabled, its rules are flushed from the kernel (docker, if it is running, is restarted) and its rules files are erased. Needs the facts gathered |
| `firewall_force_configure` | `false` | Configure the firewall even on a host outside `firewall_public_network`, e.g. a host temporarily without a public IP. Set it in the `host_vars` of that host |
| `firewall_enable_restart` | `true` | Restart iptables/ip6tables when a rules file changes, and then docker, if it is running, to recreate its chains. `false`: the new rules are only loaded on the next restart or boot |
| `configure_firewall` | `true` | `false`: leave the firewall of the host untouched, the role does nothing |

Each rules file is checked with `iptables-restore --test` (or `ip6tables-restore --test`) and
reverted to its previous content if the syntax is invalid.

Example inventory
-----------------

`group_vars/all/firewall.yml`:

```yaml
firewall_management_networks:
  - 192.0.2.0/24    # CORP
  - 198.51.100.0/24 # VPN
firewall_6_management_networks:
  - 2001:db8:1::/64 # CORP

firewall_management_rules:
  - -A INPUT -s {{ firewall_management_networks | join(',') }} -p tcp -m tcp --dport 22 -m state --state NEW -j ACCEPT -m comment --comment "SSH from CORP and VPN"
firewall_6_management_rules:
  - -A INPUT -s {{ firewall_6_management_networks | join(',') }} -p tcp -m tcp --dport 22 -m state --state NEW -j ACCEPT -m comment --comment "SSH from CORP"

firewall_monitoring_rules:
  - -A INPUT -s 192.0.2.10 -j ACCEPT -m comment --comment "MONITORING icinga"
  - -A INPUT -s 192.0.2.11 -j ACCEPT -m comment --comment "MONITORING cacti"
firewall_6_monitoring_rules:
  - -A INPUT -s 2001:db8:1::10 -j ACCEPT -m comment --comment "MONITORING icinga"

firewall_backups_rules:
  - -A INPUT -s 192.0.2.20 -m state --state NEW -m tcp -p tcp --dport 9102 -j ACCEPT -m comment --comment "BACKUPS bacula"

# Only the hosts with a public IP get the firewall
firewall_public_network: "(203.0.113.*)"
```

`group_vars/webservers.yml`:

```yaml
firewall_syn_flood_limit: 2000
firewall_specific_rules:
  - -A INPUT -p tcp -m tcp --dport 443 -m state --state NEW -j ACCEPT -m comment --comment "HTTPS"
```

Example Playbook
----------------

    - hosts: servers
      roles:
        - role: ansible-firewall

Only update the firewall:

    ansible-playbook -i <inventory> <playbook>.yml --tags firewall

License
-------

AGPL-3.0


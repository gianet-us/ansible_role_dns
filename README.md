# Ansible Role: DNS

Ansible role to deploy [CoreDNS](https://coredns.io) as an authoritative DNS
server from pre-compiled upstream binaries (not OS packages) on Debian and
Ubuntu systems.

CoreDNS is installed as a versioned directory under `coredns_opt` (e.g.
`/opt/coredns/coredns_1.14.7_linux_amd64/`), with `{{ coredns_opt }}/coredns`
kept as a symlink to the active version's binary. This keeps the install
idempotent — `coredns_restart` only fires when `coredns_version` actually
changes or the Corefile is re-templated — and old versioned downloads beyond
`coredns_keep_versions` are pruned automatically.

The base Corefile enables the `errors`, `log`, `health`, `ready` and
`prometheus` plugins, plus one `file` directive per entry in `coredns_zones`
for serving RFC1035 zone files.

**This role does not write zone file content.** It creates
`coredns_zones_dir` and declares each zone named in `coredns_zones` in the
Corefile, but the zone files themselves are the caller's responsibility —
template or copy them into `coredns_zones_dir` from the consuming playbook,
and notify the `coredns_restart` handler when they change (see the example
below).

Requirements
------------

This role requires Ansible 2.12 or higher. The target system should be
Debian or Ubuntu.

Role Variables
--------------

The following variables are defined in `defaults/main.yml`:

| Variable | Description | Default Value |
|----------|-------------|---------------|
| `coredns_name` | Name of the service, user and group | `coredns` |
| `coredns_version` | CoreDNS version to install (no leading `v`) | [latest](https://github.com/coredns/coredns/releases/latest) |
| `coredns_arch` | Release architecture to download | `amd64` |
| `coredns_keep_versions` | Number of old versioned installs to keep after pruning | `1` |
| `coredns_opt` | Installation directory | `/opt/{{ coredns_name }}` |
| `coredns_etc` | Configuration directory | `/etc/{{ coredns_name }}` |
| `coredns_url` | Release tarball URL, derived from `coredns_version`/`coredns_arch` | `https://github.com/coredns/coredns/releases/download/...` |
| `coredns_zones_dir` | Directory holding RFC1035 zone files served by the `file` plugin | `{{ coredns_etc }}/zones` |
| `coredns_port` | Port CoreDNS listens on for every zone | `53` |
| `coredns_zones` | List of zones to declare in the Corefile; see below | `[]` |
| `coredns_errors` | Enable the `errors` plugin | `true` |
| `coredns_log` | Enable the `log` plugin | `true` |
| `coredns_health` | Enable the `health` plugin | `true` |
| `coredns_health_address` | Listen address for the `health` plugin | `:8080` |
| `coredns_ready` | Enable the `ready` plugin | `true` |
| `coredns_ready_address` | Listen address for the `ready` plugin | `:8181` |
| `coredns_prometheus` | Enable the `prometheus` plugin | `true` |
| `coredns_prometheus_address` | Listen address for the `prometheus` plugin | `:9153` |
| `coredns_state_dir` | Directory for dynamic zones' bbolt databases | `/var/lib/{{ coredns_name }}` |
| `coredns_tsig_keys` | TSIG keys (`name`, `secret`) for dynamic updates; see below | `[]` |
| `coredns_tsig_secrets_file` | Where the TSIG keys are written (`0640 root:coredns`) | `{{ coredns_etc }}/tsig.keys` |
| `coredns_dynamic_zones` | Writable RFC 2136 zones this host is primary for; see below | `[]` |
| `coredns_secondary_zones` | Zones this host serves as a secondary via AXFR; see below | `[]` |

### `coredns_zones`

Each entry declares one zone the Corefile should serve via the `file`
plugin:

```yaml
coredns_zones:
  - name: example.com
    file: example.com.db   # optional, defaults to '<name>.db'
```

The referenced file must already exist under `coredns_zones_dir` by the time
CoreDNS (re)starts — a missing file does not stop CoreDNS from starting, but
that one zone answers `SERVFAIL` until the file is in place.

### Dynamic updates (RFC 2136)

Requires CoreDNS 1.15.0 or later (the first release with the `dynupdate`
plugin). Every variable below defaults to empty, which leaves the Corefile
unchanged. Zones stay read-only (`file`) unless listed in
`coredns_dynamic_zones`.

```yaml
coredns_tsig_keys:
  - name: update-key.example.org.      # FQDN with trailing dot
    secret: '{{ vault_tsig_secret }}'  # base64; the caller owns it
coredns_dynamic_zones:
  - name: acme.example.org
    file: acme.example.org.db          # seed under coredns_zones_dir; the caller
                                       # templates it. Default '<name>.db'
    persistent: true                   # default; false = in-memory only
    allow:                             # at least one
      - key: update-key.example.org.
        name: slug.acme.example.org.   # exact owner name, '@' or '*'
        types: [TXT]
    transfer_to: ['192.0.2.2']         # secondaries allowed to AXFR, and NOTIFYed
coredns_secondary_zones:               # on the secondary host
  - name: acme.example.org
    from: ['192.0.2.1']
```

Each dynamic zone gets its own server block, with `tsig` set to
`require_opcode UPDATE` so unsigned updates are refused, and `dynupdate`
persisting to a bbolt database in `coredns_state_dir`. Notes:

* `allow` takes **exact** owner names (or `@` / `*`); `dynupdate` has no
  partial wildcards such as `_acme-challenge.*.example.org.`.
* The database, including the SOA serial, is authoritative once created.
  Changing the seed file later does not change a live zone.
* The TSIG secrets are written to their own `0640 root:coredns` file with
  `no_log`, not into the Corefile.
* AXFR is not TSIG-protected, matching ordinary secondary transfers; limit
  `transfer_to` and firewall the port accordingly.
* `dynupdate` is experimental upstream and has no multi-primary replication:
  run exactly one primary and let secondaries transfer from it.

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: dns_servers
  roles:
    - role: ansible_role_dns
      vars:
        coredns_zones:
          - name: example.com

  tasks:
    - name: Template the example.com zone file
      notify: coredns_restart
      ansible.builtin.template:
        src: templates/example.com.db.j2
        dest: /etc/coredns/zones/example.com.db
        owner: coredns
        group: coredns
        mode: '0644'
```

License
-------

GPL-3.0-only

Author Information
------------------

+ Luciano Giacchetta
+ Giacchetta Networks LLC
+ https://gianet.us/engineering/ansible_role_dns

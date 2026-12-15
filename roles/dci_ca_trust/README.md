# Ansible Role: dci_ca_trust

Builds a single CA trust bundle on the host, combining the system's existing
CA bundle with the DCI internal CA certificate, for any container that needs
to trust a service whose certificate is signed by that CA (e.g. the RabbitMQ
broker's TLS listener, see `quadlet.rabbitmq`).

## Description

Consuming roles `import_role: name: dci_ca_trust` to produce one file on the
host, then mount it `:ro` into their own container(s) and point their
application at it (typically via `SSL_CERT_FILE`, or `tls_config.ca_file` for
Prometheus).

The bundle includes the system CA bundle rather than just the DCI CA on its
own, because `SSL_CERT_FILE` *replaces* a process's whole trust store rather
than adding to it -- consumers of this bundle also verify public CAs
elsewhere (SSO, S3, RHDL, ...), and a DCI-CA-only bundle would break that.

## Requirements

- A `dci_ca` variable containing `dci_ca.ca_cert` (see `dci_ca.yml` and the
  `dci_certificate_authority` role)
- A RHEL/Fedora-family host using `update-ca-trust` (see the note on
  `dci_ca_trust_system_bundle_path` below)

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `dci_ca_trust_system_bundle_path` | `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` | The host's existing system CA bundle, read and prepended to the output. This is the file `update-ca-trust extract` itself writes. |
| `dci_ca_trust_bundle_path` | `/etc/pki/dci/ca-trust-bundle.pem` | Where the combined bundle is written on the host. Also the path every consumer mounts it at inside its container -- host and container paths are the same, since this file doesn't collide with anything already in any image |

## Example Playbook

```yaml
- hosts: dci_api:&dci_ng
  become: true
  roles:
    - role: dci_ca_trust
    - role: quadlet.dci_api
```

In practice this is imported from within a consuming role's own tasks (e.g.
`quadlet.dci_api/tasks/main.yml`) rather than listed as a separate play role,
so the bundle exists before that role's containers are created.

## Architecture

### What this role does NOT do

- Mount the bundle into any container -- that is each consumer's own
  `volumes:` entry, since the in-container path and which container(s) need
  it varies per consumer.
- Set `SSL_CERT_FILE` or any application config -- also left to the consumer.
- Mint or manage the CA itself -- see the `dci_certificate_authority` role
  and the `dci_ca.yml` playbook for that.
- Restart anything when the bundle's content changes (CA rotation, or the
  system CA bundle updating). The consuming role's own `import_role: name:
  dci_ca_trust` task must carry a `notify:` for its own container(s) --
  `notify` on a static `import_role` does propagate to the handlers of the
  tasks it expands to, so this is just one `notify:` list per consumer, not a
  parameter this role takes.

### SELinux

The bundle is written with `setype: container_file_t` and consumers must
mount it `:ro` without `:Z`. `:Z` relabels a file for one container
exclusively, which breaks every other container sharing it -- and this file
is designed to be shared across multiple containers on the same host (e.g.
`dci-api` and `dci-mail-worker` both mount it).

## License

Apache License 2.0

## Author Information

This role is maintained by the Distributed CI team.

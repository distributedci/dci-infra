# Ansible Role: quadlet.rabbitmq

Deploys a single-node RabbitMQ broker as a Podman Quadlet systemd service.

## Description

The role runs the upstream RabbitMQ container image under Quadlet, following the
same pattern as the other `quadlet.*` roles in this repository. It supports:

- A cleartext AMQP listener and a TLS AMQP listener, each of which can be
  enabled or disabled independently
- TLS using a self-signed certificate issued by the DCI internal CA
  (see `dci_ca.yml` and the `dci_certificate_authority` role)
- Declarative provisioning of users, vhosts and permissions, applied to the
  running broker without a restart
- A first boot that never exposes the default `guest` account
- The built-in Prometheus metrics endpoint, over HTTP and optionally TLS

## Requirements

- `infra.quadlet` must have run on the host (provides podman and the
  `quadlet.network` podman network)
- `infra.simple` must have run on the host (provides firewalld and the zones)
- A `dci_ca` variable containing the CA data, when TLS is enabled

## Role Variables

### Container

| Variable | Default | Description |
|----------|---------|-------------|
| `rabbitmq_version` | `4.4` | Image tag (major.minor series) |
| `rabbitmq_container_image` | `public.ecr.aws/docker/library/rabbitmq:{{ rabbitmq_version }}` | Container image |
| `rabbitmq_container_network` | `quadlet.network` | Podman network |
| `rabbitmq_data_dir` | `/opt/rabbitmq/data` | Host path for `/var/lib/rabbitmq` |
| `rabbitmq_config_dir` | `/etc/rabbitmq-container` | Host path holding the rendered config, env file, definitions and certificates |
| `rabbitmq_env_file` | `{{ rabbitmq_config_dir }}/container.env` | Bootstrap credentials passed to the container |
| `rabbitmq_uid` / `rabbitmq_gid` | `999` | Must match the `rabbitmq` user inside the image |

The plain image is sufficient — the `-management` variant is **not** needed.
`rabbitmq_prometheus` is enabled by default in both, so metrics are unaffected;
the only thing `-management` adds is the management UI and HTTP API, which this
role does not use.

The version is pinned to a `major.minor` series on purpose. The `.image`
quadlet unit runs `podman image pull` every time it starts, which is once per
boot — a floating tag such as `latest` would therefore let an unattended reboot
move the broker onto a new minor or major version with no corresponding change
in configuration management. Pinning keeps patch releases flowing while making
anything larger an explicit commit.

Note that an Ansible-triggered `systemctl restart rabbitmq.service` does *not*
re-pull: the image unit is `Type=oneshot` with `RemainAfterExit=yes`, so within
a boot systemd considers the dependency already satisfied.

### Listeners

| Variable | Default | Description |
|----------|---------|-------------|
| `rabbitmq_cleartext_enabled` | `true` | Enable the cleartext AMQP listener |
| `rabbitmq_cleartext_port` | `5672` | Cleartext AMQP port |
| `rabbitmq_tls_enabled` | `true` | Enable the TLS AMQP listener |
| `rabbitmq_tls_port` | `5671` | TLS AMQP port |
| `rabbitmq_tls_verify` | `verify_none` | Whether the broker verifies client certificates |
| `rabbitmq_tls_fail_if_no_peer_cert` | `false` | Reject clients that present no certificate |
| `rabbitmq_ca_servercert_name` | `rabbitmq` | Entry to use from `dci_ca.servercerts` |

Disabling a listener also removes its published port and closes it in the
firewall. The role fails if both listeners are disabled.

### Prometheus

| Variable | Default | Description |
|----------|---------|-------------|
| `rabbitmq_prometheus_enabled` | `true` | Publish and firewall open the metrics endpoint |
| `rabbitmq_prometheus_port` | `15692` | Metrics port |
| `rabbitmq_prometheus_firewalld_zone` | `{{ simple_firewalld_monitoring_zone }}` | Zone the metrics port is opened in |

The `rabbitmq_prometheus` plugin is enabled by default in the upstream image;
this flag controls exposure, not whether the plugin runs.

### Firewall

| Variable | Default | Description |
|----------|---------|-------------|
| `rabbitmq_firewalld_zone` | `{{ simple_firewalld_rabbitmq_access_zone }}` | Zone the AMQP ports are opened in |

### Users, vhosts and permissions

| Variable | Default | Description |
|----------|---------|-------------|
| `rabbitmq_default_user` | `admin` | Administrative user, tagged `administrator`. Set to `""` to omit. |
| `rabbitmq_default_password` | `CHANGEME` | Admin password; must be overriden |
| `rabbitmq_users` | `[]` | Client users |
| `rabbitmq_vhosts` | `["/"]` | Virtual hosts to create |

```yaml
rabbitmq_users:
  - name: dci-api
    password: "{{ vault_rabbitmq_dci_api_password }}"
    tags: []
    permissions:
      - vhost: /
        configure: ".*"
        write: ".*"
        read: ".*"
```

Two mechanisms are involved, each doing one job:

| Mechanism | Job | Restart? |
|-----------|-----|----------|
| `RABBITMQ_DEFAULT_USER` / `_PASS` in `container.env` | create the admin account on the **first** boot, so `guest` is never created | n/a — first boot only |
| `rabbitmqctl import_definitions` (`tasks/users.yml`) | apply **all** users, vhosts and permissions to the running broker | **no** |

The env variables only apply when the node starts against an empty database;
on every later start they are ignored. Their sole purpose is to guarantee
there is no window in which the broker is reachable with the well-known
`guest` account. Because of this, `load_definitions` is deliberately **not**
set in the broker config: doing so would make RabbitMQ ignore the env
variables entirely.

Everything else — including re-asserting the admin account — is applied by
importing the definitions file into the running node. The import runs when
either the rendered file changed, or a configured user is missing from the
broker. That second condition matters after the data volume has been
recreated: without it, an unchanged file would leave only the bootstrap admin.

Import is **additive**. Removing a user from `rabbitmq_users` does not remove
it from the broker; that needs `rabbitmqctl delete_user` by hand.

`community.rabbitmq.rabbitmq_user` is not used. It could not update an
existing user over the HTTP API until
[#219](https://github.com/ansible-collections/community.rabbitmq/pull/219)
(merged 2026-12-02, fixing
[#217](https://github.com/ansible-collections/community.rabbitmq/issues/217)),
and that fix is not in a release — the collection ships roughly annually.
Using it would also require the `-management` image, a published HTTP port and
an admin account purely to authenticate with. Worth revisiting once released.

All passwords should come from vault-encrypted inventory values. They are
written to disk in `container.env` and `definitions.json`, both mode `0640`
and root-owned, in the same way the other roles here write their `.env` files.

Queues, exchanges and bindings are deliberately not managed here: the DCI
applications declare their own on connect, so the definitions file ships them
empty and the applications remain the single source of truth for topology.

## Example Playbook

```yaml
- hosts: dci_rabbitmq:&dci_ng
  become: true
  roles:
    - role: quadlet.rabbitmq
```

## Architecture

### Files created

- `/etc/rabbitmq-container/30-dci.conf` — broker configuration drop-in
  (listeners, TLS, metrics), bind-mounted to `/etc/rabbitmq/conf.d/30-dci.conf`
- `/etc/rabbitmq-container/container.env` — `RABBITMQ_DEFAULT_USER` / `_PASS`,
  referenced by `EnvironmentFile=` in the quadlet unit
- `/etc/rabbitmq-container/definitions.json` — every user, vhost and
  permission, imported into the running broker by `tasks/users.yml`
- `/etc/rabbitmq-container/certs/{ca-certificate.pem,certificate.pem,certificate.key}`
- `/etc/containers/systemd/rabbitmq.image`
- `/etc/containers/systemd/rabbitmq.container`

### Mounts

`30-dci.conf` is mounted as a single file into `/etc/rabbitmq/conf.d/`, so the
image's own drop-ins survive — `10-defaults.conf` (which enables console
logging, needed for journald) and
`20-management_agent.disable_metrics_collector.conf`. Ours is numbered `30-`
so it sorts after both.

`rabbitmq_config_dir` is **also** mounted whole, at `/etc/rabbitmq/dci/`, and
that is the copy `import_definitions` reads. This has to be a directory mount:
Ansible rewrites files atomically, and a single-file bind mount stays pinned
to the original inode, so the running container would keep reading stale
content and the import would silently apply nothing.

Config files are labelled `container_file_t` by the role and mounted `:ro`
without `:Z`. `:Z` would relabel a file for one container exclusively, which
breaks any other container sharing it.

### Node name

The Quadlet template sets `HostName=rabbitmq`, so the broker's node name is
`rabbit@rabbitmq` and its data lives under
`/var/lib/rabbitmq/mnesia/rabbit@rabbitmq`. This is stable across instance
replacement, but it differs from a broker previously run with `--network=host`
and no explicit hostname: such a data directory will **not** be picked up.

### Health check

`rabbitmq-diagnostics -q ping`, which uses the Erlang distribution channel and
therefore stays valid whichever AMQP listeners are enabled.

## Handlers

- `Restart rabbitmq` — restarts `rabbitmq.service`. Notified only by changes
  that the broker reads at boot: `30-dci.conf` and the quadlet units.
- `Reload rabbitmq certificates` — `rabbitmqctl eval 'ssl:clear_pem_cache().'`,
  notified when the certificate files change. Rotating a certificate does not
  need a restart; the TLS listeners re-read from disk on the next handshake.
  Existing TLS connections keep the old certificate until they reconnect.

Changes to `container.env` notify nothing: those variables only take effect on
a first boot, so restarting for them would drop connections to no purpose. A
changed admin password is applied live by the definitions import instead.

## License

Apache License 2.0

## Author Information

This role is maintained by the Distributed CI team.

---
title: Deploy a charmed store in offline mode
description: Deploy the Enterprise Store charm in offline mode with an installation bundle and shared filesystem or S3-compatible storage.
---

# Deploy a charmed store in offline mode

In offline mode, the charm installs the Enterprise Store from an attached
`store-bundle` resource rather than the Snap Store. Blob storage is provided by
either a shared filesystem through the
[filesystem-client subordinate charm](https://charmhub.io/filesystem-client),
or an S3-compatible backend through the
[s3-integrator charm](https://charmhub.io/s3-integrator).

For a deployment that proxies the global Snap Store, see the
{doc}`proxy-mode deployment guide <deploy-charmed-proxy>`.

Offline mode requires:

- The `store-bundle` resource, containing the snaps and assertions to install.
- The `offline` config option set to `true`.
- The storage relation required by the selected `storage-backend`.
- TLS certificates for the PostgreSQL charm.

| `storage-backend` | Required integration | Description |
|---|---|---|
| `filesystem` (default) | `enterprise-store:shared-filesystem` ↔ `filesystem-client:mount` | Stores blobs on a shared filesystem mounted on each store unit. |
| `s3` | `enterprise-store:s3-credentials` ↔ `s3-integrator:s3-credentials` | Stores blobs in an S3-compatible service. |

The unit remains blocked until the relation for the selected backend is
established. The `storage-backend` option only applies when `offline` is `true`.

## Prerequisites

### Prepare the air-gapped environment

Before deploying, make the Juju and LXD snaps, charm artifacts and resources,
machine images, and required packages available inside the air-gapped
environment. The storage service and package repositories used by the charms
must be reachable without internet access.

Download the required charms while connected, selecting revisions compatible
with the machines' Ubuntu bases and architecture. The Enterprise Store charm
runs on Ubuntu 24.04 LTS amd64. Select a revision with `storage-backend` support.
The examples below use local `.charm` files named `enterprise-store.charm`,
`postgresql.charm`, `self-signed-certificates.charm`, `filesystem-client.charm`,
`nfs-server-proxy.charm`, and `s3-integrator.charm`; replace these paths with
your actual artifact filenames and supply any additional resources required
by the selected charms.

### Controller

You need Juju 3.x and a controller on a machine cloud, such as LXD. The
following commands can be run during connected preparation; in the air-gapped
environment, install from the snaps and assertions prepared beforehand:

```bash
sudo snap install juju
sudo snap install lxd
lxd init --auto
juju bootstrap localhost "<controller-name>"
```

### PostgreSQL

The charm requires a PostgreSQL database over the `postgresql_client`
interface. In offline mode, the PostgreSQL database must have TLS enabled and
certificates supplied. See the [PostgreSQL charm](https://charmhub.io/postgresql).
The Enterprise Store currently supports only PostgreSQL v14 (PostgreSQL charm
channels `14/*`). TLS can be enabled on the PostgreSQL charm using the
[`tls-certificates` interface](https://charmhub.io/integrations/tls-certificates).

## Prepare the offline store bundle

On an internet-connected machine, use `store-admin` to register the store and
produce `offline-snap-store.tar.gz`:

```bash
store-admin register --offline https://offline.example.com
```

The archive contains an `offline-snap-store/` directory with the `snapd`,
`core22`, and `enterprise-store` snaps and matching assertions. It also contains
`proxy.assert` and `registration_bundle.b64`. For more information about
registration and post-deployment operations such as `push-snap`, see
{doc}`Offline store (air-gapped mode) <airgap>`.

## Attach the store-bundle resource

Attach the archive at deployment time, as shown below, or attach it to an
existing application:

```bash
juju attach-resource enterprise-store \
    store-bundle=./offline-snap-store.tar.gz
```

The charm installs all three snaps together. On first bootstrap only, it writes
`proxy.assert` to
`/var/snap/enterprise-store/common/nginx/airgap/store.assert`. Attaching a
bundle later does not reapply the store assertion.

## Configure the registration bundle

Extract the registration bundle and provide its contents as charm
configuration:

```bash
tar xzf offline-snap-store.tar.gz \
    offline-snap-store/registration_bundle.b64
juju config enterprise-store \
    registration_bundle="$(cat offline-snap-store/registration_bundle.b64)"
```

For the Juju bundle examples, copy the extracted file into the same directory
as the bundle YAML file:

```bash
cp offline-snap-store/registration_bundle.b64 ./registration_bundle.b64
```

## Configure shared filesystem storage

With `storage-backend=filesystem`, the charm requires shared blob storage
through `filesystem-client`. The subordinate mounts the filesystem on each
Enterprise Store unit, using connection details supplied by a compatible
[charm providing `filesystem_info`](https://charmhub.io/integrations/filesystem_info).

Using NFS as an example, the
[nfs-server-proxy charm](https://charmhub.io/nfs-server-proxy)
connects to an existing NFS server and export. It supplies the connection
details; it does not deploy the NFS server. The export must be reachable and
writable from every Enterprise Store unit, and all units must use the same
shared storage.

The machines running the store must be able to mount the filesystem.
**Unprivileged LXD containers cannot perform the required mount, so use virtual
machines with the constraint `virt-type=virtual-machine` when deploying on LXD.**

After deploying Enterprise Store, configure and integrate the storage charms:

```bash
juju deploy ./nfs-server-proxy.charm nfs-server-proxy \
    --config hostname="<nfs-host>" \
    --config path="<exported-path>" \
    --config port=2049
juju deploy ./filesystem-client.charm filesystem-client
juju integrate nfs-server-proxy:filesystem filesystem-client:filesystem
juju integrate enterprise-store:shared-filesystem filesystem-client:mount
```

The charm requests a writable mount at
`/var/snap/enterprise-store/common/snapstorage-local`, with `noexec`, `nosuid`,
and `nodev` enabled. The charm config value is `filesystem`; `local` is the
corresponding snap backend value.

## Configure S3 storage

With `storage-backend=s3`, the charm requires the `s3-credentials` relation to
[s3-integrator](https://charmhub.io/s3-integrator). Set this option explicitly in
S3 deployment configurations, including existing configurations used to upgrade
to a charm version with filesystem support.

After deploying `s3-integrator`, provide its credentials through a Juju secret,
using the secret identifier returned by `juju add-secret`. Replace each
placeholder with the value for your S3 service:

```bash
juju deploy s3-integrator --channel 2/stable
juju add-secret s3-creds \
    access-key="<access-key>" secret-key="<secret-key>"
juju grant-secret s3-creds s3-integrator
juju config s3-integrator \
    credentials=secret:<secret-id> \
    endpoint=<s3-endpoint> \
    bucket=<bucket-name>
```

The integration maps S3 data to the snap configuration as follows and sets
`proxy.storage.backend` to `s3`:

| `s3-integrator` field | Enterprise Store snap configuration |
|---|---|
| `access-key` | `proxy.storage.s3.access-key-id` |
| `secret-key` | `proxy.storage.s3.secret-access-key` |
| `bucket` | `proxy.storage.s3.unscanned-container-name` |
| `bucket` | `proxy.storage.s3.scanned-container-name` |
| `endpoint` | `proxy.storage.s3.server-url` |
| `region` | `proxy.storage.s3.region` |
| `s3-uri-style` | `proxy.storage.s3.use-path-style` |

## Deploy with the Juju CLI

### Shared filesystem CLI deployment

```bash
juju deploy ./postgresql.charm postgresql
juju deploy ./enterprise-store.charm enterprise-store \
    --config offline=true \
    --config storage-backend=filesystem \
    --constraints "virt-type=virtual-machine" \
    --resource store-bundle=./offline-snap-store.tar.gz
juju deploy ./self-signed-certificates.charm self-signed-certificates
juju integrate postgresql:database enterprise-store:database
juju integrate postgresql:certificates self-signed-certificates:certificates
```

Run the commands in
[Configure shared filesystem storage](#configure-shared-filesystem-storage)
to deploy and integrate the filesystem charms, then provide the registration
bundle extracted earlier:

```bash
juju config enterprise-store \
    registration_bundle="$(cat offline-snap-store/registration_bundle.b64)"
```

### S3 CLI deployment

```bash
juju deploy ./postgresql.charm postgresql
juju deploy ./enterprise-store.charm enterprise-store \
    --config offline=true \
    --config storage-backend=s3 \
    --resource store-bundle=./offline-snap-store.tar.gz
juju deploy ./s3-integrator.charm s3-integrator
juju deploy ./self-signed-certificates.charm self-signed-certificates
juju integrate postgresql:database enterprise-store:database
juju integrate postgresql:certificates self-signed-certificates:certificates
juju integrate s3-integrator:s3-credentials enterprise-store:s3-credentials
```

Configure the `s3-integrator` credentials and connection details as shown in
[Configure S3 storage](#configure-s3-storage), then provide the registration
bundle:

```bash
juju config enterprise-store \
    registration_bundle="$(cat offline-snap-store/registration_bundle.b64)"
```

For either backend, wait for `juju status` to report the Enterprise Store unit
as active. A new store bundle can be attached later as shown in
[Attach the store-bundle resource](#attach-the-store-bundle-resource).

## Deploy with a Juju bundle

The examples below assume the local charm artifacts,
`offline-snap-store.tar.gz`, and `registration_bundle.b64` are available
alongside the bundle YAML file.

### Shared filesystem bundle

Save the following as `offline-filesystem-bundle.yaml`, replacing the NFS host
and exported path with those of your existing NFS server:

```yaml
applications:
  postgresql:
    charm: ./postgresql.charm
    num_units: 1
  self-signed-certificates:
    charm: ./self-signed-certificates.charm
    num_units: 1
  nfs-server-proxy:
    charm: ./nfs-server-proxy.charm
    num_units: 1
    options:
      hostname: <nfs-host>
      path: <exported-path>
      port: 2049
  filesystem-client:
    charm: ./filesystem-client.charm
    num_units: 0
  enterprise-store:
    charm: ./enterprise-store.charm
    num_units: 3
    constraints: "virt-type=virtual-machine"
    options:
      offline: true
      storage-backend: filesystem
      registration_bundle: include-file://registration_bundle.b64
    resources:
      store-bundle: ./offline-snap-store.tar.gz

relations:
- - postgresql:database
  - enterprise-store:database
- - nfs-server-proxy:filesystem
  - filesystem-client:filesystem
- - enterprise-store:shared-filesystem
  - filesystem-client:mount
- - postgresql:certificates
  - self-signed-certificates:certificates
```

The filesystem-client is a subordinate, so its units are created on the
Enterprise Store machines through the relation rather than deployed separately.

```bash
juju deploy ./offline-filesystem-bundle.yaml
```

### S3 bundle

Save the following as `offline-s3-bundle.yaml`:

```yaml
applications:
  postgresql:
    charm: ./postgresql.charm
    num_units: 1
  self-signed-certificates:
    charm: ./self-signed-certificates.charm
    num_units: 1
  s3-integrator:
    charm: ./s3-integrator.charm
    num_units: 1
  enterprise-store:
    charm: ./enterprise-store.charm
    num_units: 3
    options:
      offline: true
      storage-backend: s3
      registration_bundle: include-file://registration_bundle.b64
    resources:
      store-bundle: ./offline-snap-store.tar.gz

relations:
- - postgresql:database
  - enterprise-store:database
- - s3-integrator:s3-credentials
  - enterprise-store:s3-credentials
- - postgresql:certificates
  - self-signed-certificates:certificates
```

```bash
juju deploy ./offline-s3-bundle.yaml
```

Configure the `s3-integrator` credentials and connection details as shown in
[Configure S3 storage](#configure-s3-storage).

## Storage status and troubleshooting

Once the store bundle is installed and the database is connected, the selected
storage backend must be ready before deployment can complete:

| Condition | Status | Message |
|---|---|---|
| Filesystem selected, relation missing | Blocked | `The shared-filesystem relation is not established` |
| Filesystem related, mount not confirmed | Waiting | `Waiting for shared filesystem to be mounted` |
| S3 selected, relation missing | Blocked | `The s3-credentials relation is not established` |
| Unsupported backend value | Blocked | `Invalid storage-backend: <value>, must be 'filesystem' or 's3'` |

For a waiting filesystem deployment, check filesystem-client's status, the
filesystem-provider configuration, connectivity to the storage server, and
whether the store machines can mount the filesystem. Removing the
`shared-filesystem` relation blocks the store again; if the relation remains but
the mount is lost, the store waits for it to be remounted. If the Enterprise
Store units are unprivileged LXD containers, you will see
`Waiting for shared filesystem to be mounted`. In this scenario, remove the
units and redeploy as virtual machines.

For a multi-unit deployment, continue with {doc}`Deploy a highly available
charmed store <deploy-charmed-ha>`. See the {doc}`charm reference
</reference/charm>` for resource and integration details.

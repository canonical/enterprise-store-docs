---
title: Deploy a charmed store in offline mode
description: Deploy an offline Enterprise Store with Juju to serve snaps in an air-gapped environment.
---

# Deploy a charmed store in offline mode

Deploy an offline Enterprise Store with Juju to serve snaps to devices in an air-gapped environment.

## Prerequisites

- Juju 3.x with a controller and model on a machine cloud.
- An internet-connected machine with the Juju and `store-admin` snaps installed, and a
  way to transfer files into the air-gapped environment.
- For an HTTPS store URL: a PEM certificate and private key for
  the store's hostname, available in the air-gapped environment.

## Deploy

:::{note}
PostgreSQL requires TLS in offline mode. The examples use the
`self-signed-certificates` charm to provide PostgreSQL with certificates.
:::

On the connected machine, download the charms used by both storage options:

```bash
juju download enterprise-store --channel latest/stable --base ubuntu@24.04 --filepath ./enterprise-store.charm
juju download postgresql --channel 14/stable --filepath ./postgresql.charm
juju download self-signed-certificates --channel 1/stable --filepath ./self-signed-certificates.charm
```

For the shared filesystem examples, download the NFS and filesystem charms:

```bash
juju download filesystem-client --channel latest/beta --base ubuntu@24.04 --filepath ./filesystem-client.charm
juju download nfs-server-proxy --channel latest/stable --filepath ./nfs-server-proxy.charm
```

For S3 storage, download the S3 integrator charm:

```bash
juju download s3-integrator --channel 2/stable --filepath ./s3-integrator.charm
```

Download any additional resources required by your selected charm revisions.
Register the store using the URL that devices will use, including the intended
HTTP or HTTPS scheme. This creates `offline-snap-store.tar.gz`:

```bash
store-admin register --offline http://offline.example.com
```

Transfer the downloaded charms, any additional resources, and
`offline-snap-store.tar.gz` to a directory on the machine from which you will
run Juju in the air-gapped environment. From that directory, extract the
registration bundle:

```bash
tar xzf offline-snap-store.tar.gz --strip-components=1 offline-snap-store/registration_bundle.b64
```

Choose a storage backend and deployment method. Run the commands from the same
directory as the local charm files and offline bundle.

:::::::::{tab-set}

::::::::{tab-item} Shared filesystem

:::{note}
The examples use NFS. You can use another shared filesystem supported by
`filesystem-client` with a proxy charm that provides the `filesystem_info`
interface. Integrate the proxy's `filesystem` endpoint with
`filesystem-client:filesystem`.

For examples of configuring NFS and CephFS proxies, see [How to deploy a shared
filesystem](https://ubuntu.com/hpc/docs/latest/howto/deploy/deploy-shared-filesystem/#how-to-deploy-a-shared-filesystem)
in the Charmed HPC documentation.
:::

::::::{tab-set}

:::::{tab-item} CLI

Replace the NFS hostname, export path, and port with your server's values.
The constraint deploys the store on a virtual machine; omit it if your machine
cloud does not require it for filesystem mounts.

```bash
juju deploy ./postgresql.charm postgresql
juju deploy ./self-signed-certificates.charm self-signed-certificates
juju deploy ./enterprise-store.charm enterprise-store \
    --config offline=true \
    --config storage-backend=filesystem \
    --config registration_bundle="$(cat registration_bundle.b64)" \
    --constraints "virt-type=virtual-machine" \
    --resource store-bundle=./offline-snap-store.tar.gz
juju deploy ./nfs-server-proxy.charm nfs-server-proxy \
    --config hostname="<nfs-host>" \
    --config path="<exported-path>" \
    --config port=2049
juju deploy ./filesystem-client.charm filesystem-client
juju integrate postgresql:certificates self-signed-certificates:certificates
juju integrate postgresql:database enterprise-store:database
juju integrate nfs-server-proxy:filesystem filesystem-client:filesystem
juju integrate enterprise-store:shared-filesystem filesystem-client:mount
```

If you registered an HTTPS URL, configure
the certificate and private key using your local PEM files:

```bash
juju config enterprise-store \
    certificate="$(cat certificate.pem)" \
    private_key="$(cat private-key.pem)"
```

:::::

:::::{tab-item} Bundle

Save the following as `offline-filesystem-bundle.yaml` in the same directory as
the charm files and `registration_bundle.b64`. Replace the NFS hostname, export
path, and port with your server's values. The constraint deploys the store on a
virtual machine; omit it if your machine cloud does not require it for
filesystem mounts.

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
    num_units: 1
    constraints: "virt-type=virtual-machine"
    options:
      offline: true
      storage-backend: filesystem
      registration_bundle: include-file://registration_bundle.b64
      # If registered domain is HTTPS:
      # certificate: include-file://certificate.pem
      # private_key: include-file://private-key.pem
    resources:
      store-bundle: ./offline-snap-store.tar.gz

relations:
- - postgresql:certificates
  - self-signed-certificates:certificates
- - postgresql:database
  - enterprise-store:database
- - nfs-server-proxy:filesystem
  - filesystem-client:filesystem
- - enterprise-store:shared-filesystem
  - filesystem-client:mount
```

Deploy the bundle:

```bash
juju deploy ./offline-filesystem-bundle.yaml
```

:::::

::::::

::::::::

::::::::{tab-item} S3

::::::{tab-set}

:::::{tab-item} CLI

Deploy and integrate the applications:

```bash
juju deploy ./postgresql.charm postgresql
juju deploy ./self-signed-certificates.charm self-signed-certificates
juju deploy ./enterprise-store.charm enterprise-store \
    --config offline=true \
    --config storage-backend=s3 \
    --config registration_bundle="$(cat registration_bundle.b64)" \
    --resource store-bundle=./offline-snap-store.tar.gz
juju deploy ./s3-integrator.charm s3-integrator
juju integrate postgresql:certificates self-signed-certificates:certificates
juju integrate postgresql:database enterprise-store:database
juju integrate s3-integrator:s3-credentials enterprise-store:s3-credentials
```

Create and grant a secret with your S3 credentials:

```bash
juju add-secret s3-creds \
    access-key="<access-key>" secret-key="<secret-key>"
juju grant-secret s3-creds s3-integrator
```

Configure the S3 integrator with the complete secret URI returned by
`juju add-secret`, your endpoint, and your bucket:

```bash
juju config s3-integrator \
    credentials="<secret-uri>" \
    endpoint="<s3-endpoint>" \
    bucket="<bucket-name>"
```

If you registered an HTTPS URL and Enterprise Store terminates TLS, configure
the certificate and private key using your local PEM files:

```bash
juju config enterprise-store \
    certificate="$(cat certificate.pem)" \
    private_key="$(cat private-key.pem)"
```

:::::

:::::{tab-item} Bundle

Save the following as `offline-s3-bundle.yaml` in the same directory as the
charm files and `registration_bundle.b64`:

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
    num_units: 1
    options:
      offline: true
      storage-backend: s3
      registration_bundle: include-file://registration_bundle.b64
      # If registered domain is HTTPS:
      # certificate: include-file://certificate.pem
      # private_key: include-file://private-key.pem
    resources:
      store-bundle: ./offline-snap-store.tar.gz

relations:
- - postgresql:certificates
  - self-signed-certificates:certificates
- - postgresql:database
  - enterprise-store:database
- - s3-integrator:s3-credentials
  - enterprise-store:s3-credentials
```

Deploy the bundle, then create and grant a secret with your S3 credentials:

```bash
juju deploy ./offline-s3-bundle.yaml
juju add-secret s3-creds \
    access-key="<access-key>" secret-key="<secret-key>"
juju grant-secret s3-creds s3-integrator
```

Configure the S3 integrator with the complete secret URI returned by
`juju add-secret`, your endpoint, and your bucket:

```bash
juju config s3-integrator \
    credentials="<secret-uri>" \
    endpoint="<s3-endpoint>" \
    bucket="<bucket-name>"
```

:::::

::::::

::::::::

:::::::::

Wait for the Enterprise Store unit to report `active`:

```bash
juju status --watch 5s
```

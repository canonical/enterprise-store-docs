---
title: Deploy a highly available charmed store
description: Scale the Enterprise Store charm and place its units behind the HAProxy charm.
---

# Deploy a highly available charmed store

Run multiple Enterprise Store units behind HAProxy to continue serving requests
if a store unit becomes unavailable.

## Prerequisites

- Juju 3.x with a controller and model on a machine cloud.
- Follow either {doc}`Deploy a charmed store in proxy mode
  <deploy-charmed-proxy>` or {doc}`Deploy a charmed store in offline mode
  <deploy-charmed-offline>`.
- Register the store using the HTTP or HTTPS URL that devices will use to reach
  HAProxy.

## Deploy

For an offline deployment, download the HAProxy charm on a connected machine
and transfer `haproxy.charm` to the machine from which you run Juju. Make the
packages required by HAProxy available inside the air-gapped environment:

```bash
juju download haproxy --channel 2.8/stable --filepath ./haproxy.charm
```

:::{note}
For the `haproxy-route` integration, the HAProxy charm requires a certificate
provider even if devices use HTTP. The examples use `self-signed-certificates`
to provide a certificate for the registered hostname. The offline deployment
guide already deploys this charm for PostgreSQL, so reuse it.
:::

:::::{tab-set}

::::{tab-item} CLI

If `self-signed-certificates` is not already deployed in an online model, deploy
it:

```bash
juju deploy self-signed-certificates --channel 1/stable
```

HAProxy terminates client TLS. If they are set, reset the Enterprise Store
certificate and key before creating the HAProxy integration:

```bash
juju config enterprise-store --reset certificate --reset private_key
```

Deploy HAProxy, replacing `<store-hostname>` with the hostname in the
registration bundle. For an online model:

```bash
juju deploy haproxy --channel 2.8/stable \
    --config external-hostname="<store-hostname>"
```

For an offline model, use the local charm instead:

```bash
juju deploy ./haproxy.charm haproxy \
    --config external-hostname="<store-hostname>"
```

Integrate HAProxy with the certificate provider and Enterprise Store, then add
two units to the existing single-unit store:

```bash
juju integrate haproxy:certificates self-signed-certificates:certificates
juju integrate enterprise-store:haproxy-route haproxy:haproxy-route
juju add-unit enterprise-store -n 2
```

::::

::::{tab-item} Bundle

Before deploying the bundle from the selected guide, set `num_units: 3` for
`enterprise-store`. Keep its other settings, including any offline resource and
storage configuration. Remove `certificate` and `private_key` from its options
if present; HAProxy terminates client TLS.

Add HAProxy under `applications`, replacing `<store-hostname>` with the
registered hostname:

```yaml
  haproxy:
    charm: haproxy
    channel: 2.8/stable
    num_units: 1
    options:
      external-hostname: <store-hostname>
```

For an offline bundle, set `charm: ./haproxy.charm` and remove the `channel`
line. Place `haproxy.charm` alongside the bundle.

The offline bundles already include `self-signed-certificates`. For the proxy
bundle, add it under `applications`:

```yaml
  self-signed-certificates:
    charm: self-signed-certificates
    channel: 1/stable
    num_units: 1
```

Add these entries to the bundle's existing `relations` list:

```yaml
- - haproxy:certificates
  - self-signed-certificates:certificates
- - enterprise-store:haproxy-route
  - haproxy:haproxy-route
```

Deploy the updated bundle, using its filename. For example:

```bash
juju deploy ./proxy-bundle.yaml
```

For offline S3 storage, configure the S3 credentials after deployment as shown
in the offline guide. To add HA to a store that is already deployed, use the
CLI instructions instead.

::::

::::{tab-item} Terraform

Extend the Terraform-managed proxy deployment from the proxy guide. The example
uses the same `model_uuid` variable and `juju_application.enterprise_store`
resource. For an air-gapped deployment using local charm files, use the CLI or
Bundle tab instead.

In the existing Enterprise Store resource, set `units = 3` and remove
`certificate` and `private_key` from its `config` map if present; HAProxy
terminates client TLS.

Add the following resources to the same Terraform configuration. Replace
`<store-hostname>` with the hostname in the registration bundle:

```hcl
resource "juju_application" "self_signed_certificates" {
  name       = "self-signed-certificates"
  model_uuid = var.model_uuid

  charm {
    name    = "self-signed-certificates"
    channel = "1/stable"
  }

  units = 1
}

resource "juju_application" "haproxy" {
  name       = "haproxy"
  model_uuid = var.model_uuid

  charm {
    name    = "haproxy"
    channel = "2.8/stable"
  }

  units = 1
  config = {
    external-hostname = "<store-hostname>"
  }
}

resource "juju_integration" "haproxy_certificates" {
  model_uuid = var.model_uuid

  application {
    name     = juju_application.haproxy.name
    endpoint = "certificates"
  }

  application {
    name     = juju_application.self_signed_certificates.name
    endpoint = "certificates"
  }
}

resource "juju_integration" "haproxy_route" {
  model_uuid = var.model_uuid

  application {
    name     = juju_application.enterprise_store.name
    endpoint = "haproxy-route"
  }

  application {
    name     = juju_application.haproxy.name
    endpoint = "haproxy-route"
  }
}
```

If the certificate provider is already managed by this Terraform configuration,
reuse its resource instead of adding another one.

Apply the changes, replacing `<model-uuid>` with the model UUID:

```bash
terraform apply -var="model_uuid=<model-uuid>"
```

::::

:::::

Configure the store hostname to resolve to the HAProxy unit's address, shown by:

```bash
juju status haproxy
```

If the store uses HTTPS and `self-signed-certificates`, wait for the certificate
unit to become active, then obtain its CA certificate:

```bash
juju run self-signed-certificates/leader get-ca-certificate
```

For HTTPS, save the returned PEM certificate as `store-ca.crt`. If using another
certificate provider, save its CA certificate as `store-ca.crt` instead. Ensure
the store units and client devices trust the CA. See {doc}`Enhance Enterprise
Store's security <security>` for certificate trust instructions.

Wait for HAProxy and all three Enterprise Store units to report `active`:

```bash
juju status --watch 5s
```

Check the registered URL through HAProxy, replacing `store.example.com` with
the registered hostname. For an HTTP URL:

```bash
curl --fail http://store.example.com/_status/check
```

For an HTTPS URL, use the CA certificate:

```bash
curl --fail --cacert ./store-ca.crt https://store.example.com/_status/check
```

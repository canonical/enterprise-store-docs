---
title: Deploy a charmed store in proxy mode
description: Deploy the Enterprise Store charm in its default online proxy mode with PostgreSQL.
---

# Deploy a charmed store in proxy mode

Deploy an Enterprise Store that proxies requests to the global Snap Store.

## Prerequisites

- Juju 3.x with a controller and model on a machine cloud.
- For an HTTPS store URL: a PEM certificate and private key for
  the store's hostname.

## Deploy

Register the store using the URL that devices will use, including the intended
HTTP or HTTPS scheme:

```bash
store-admin register http://store.example.com --output-file registration_bundle.b64
```

:::::{tab-set}

::::{tab-item} CLI

Deploy PostgreSQL and Enterprise Store, then integrate them:

```bash
juju deploy postgresql --channel 14/stable
juju deploy enterprise-store --channel latest/stable \
    --config registration_bundle="$(cat registration_bundle.b64)"
juju integrate postgresql:database enterprise-store:database
```

If you registered an HTTPS URL, configure
the certificate and private key using your local PEM files:

```bash
juju config enterprise-store \
    certificate="$(cat certificate.pem)" \
    private_key="$(cat private-key.pem)"
```

::::

::::{tab-item} Bundle

Save the following as `proxy-bundle.yaml` in the same directory as
`registration_bundle.b64`:

```yaml
applications:
  postgresql:
    charm: postgresql
    channel: 14/stable
    num_units: 1
  enterprise-store:
    charm: enterprise-store
    channel: latest/stable
    num_units: 1
    options:
      registration_bundle: include-file://registration_bundle.b64
      # If registered domain is HTTPS:
      # certificate: include-file://certificate.pem
      # private_key: include-file://private-key.pem

relations:
- - postgresql:database
  - enterprise-store:database
```

Deploy the bundle:

```bash
juju deploy ./proxy-bundle.yaml
```

::::

::::{tab-item} Terraform

With Terraform installed, save the following as `main.tf` in the same directory
as `registration_bundle.b64`. The provider uses the current Juju controller.

```hcl
terraform {
  required_providers {
    juju = {
      source  = "juju/juju"
      version = "~> 2.2.1"
    }
  }
}

provider "juju" {}

variable "model_uuid" {
  type = string
}

resource "juju_application" "postgresql" {
  name       = "postgresql"
  model_uuid = var.model_uuid

  charm {
    name    = "postgresql"
    channel = "14/stable"
  }

  units = 1
}

resource "juju_application" "enterprise_store" {
  name       = "enterprise-store"
  model_uuid = var.model_uuid

  charm {
    name    = "enterprise-store"
    channel = "latest/stable"
  }

  units = 1
  config = {
    registration_bundle = file("${path.module}/registration_bundle.b64")
    # If registered domain is HTTPS:
    # certificate = file("${path.module}/certificate.pem")
    # private_key = file("${path.module}/private-key.pem")
  }
}

resource "juju_integration" "database" {
  model_uuid = var.model_uuid

  application {
    name     = juju_application.postgresql.name
    endpoint = "database"
  }

  application {
    name     = juju_application.enterprise_store.name
    endpoint = "database"
  }
}
```

Run the following commands, replacing `<model-uuid>` with the UUID shown by
`juju show-model`:

```bash
terraform init
terraform apply -var="model_uuid=<model-uuid>"
```

::::

:::::

Wait for the Enterprise Store unit to report `active`:

```bash
juju status --watch 5s
```

# cluster-certificates

Helm chart that supplies the TLS certificates of a cluster.

## Contents

| Resource | Purpose |
| --- | --- |
| Let's Encrypt `ClusterIssuer`s | Sign the public wildcard certificates. They use a DNS record in Cloudflare. |
| Cloudflare token | An `InfisicalStaticSecret` that reads `CLOUDFLARE_API_TOKEN` into the Secret `cloudflare-token-secret`. |
| Internal CA | Signs the certificates of the databases, Redis and MinIO. Its private key stays in the release namespace. |
| trust-manager and its `Bundle` | Copy only the public certificate of the internal CA (`ca.crt`) to all other namespaces, also to new ones. |
| Wildcard certificates | Reflector copies their Secrets, with the private key, to the namespaces in `reflector`. |

cert-manager renews all certificates. A renewal does not need a chart release.

## Before the first install

Install these first:

- cert-manager with its CRDs. trust-manager also needs it for its webhook certificate.
- The Infisical operator, with the `InfisicalAuth` in `infisical.authRef`.
- Reflector.

Install the chart in the namespace `cert-manager`. cert-manager reads the Secrets of a `ClusterIssuer` only from there.

## Values

Environment values are in `cluster-config` (`apps/<env>/cluster-certificates.yaml`). All parts are off by default.

| Value | Default | Function |
| --- | --- | --- |
| `acme.enabled` | `false` | Create the Let's Encrypt issuers. |
| `acme.email`, `acme.dnsZones` | empty | Account email and DNS zones. Required when `acme.enabled` is `true`. |
| `acme.issuers` | production and staging | Name and server of each issuer. |
| `cloudflareToken.enabled` | `false` | Read the Cloudflare token from Infisical. |
| `infisical.*` | see `values.yaml` | Location of the token in Infisical. |
| `internalCA.enabled` | `false` | Create the internal CA and its issuers, and install trust-manager. |
| `internalCA.name`, `commonName`, `secretName`, `issuerName` | see `values.yaml` | Names that other charts use. Do not change them. |
| `wildcardCertificates[]` | `[]` | `name`, `secretName`, `domain` and `issuer`. The certificate contains the domain and `*.<domain>`. |
| `wildcardCertificates[].reflector` | all namespaces | List of namespaces that get a copy of the Secret. |
| `trust-manager.*` | see `values.yaml` | Values of the upstream chart. |

`trust-manager.secretTargets.authorizedSecrets` must contain `internalCA.secretName`. If it does not, the render fails.

## Internal CA

The CA is valid for 1 year and renews 120 days before it expires, with the same private key.
Workloads that read the CA file only at startup must restart after the renewal.

If the `Bundle` is deleted, trust-manager removes `ca.crt` from all namespaces, and workloads that mount it cannot start.
To move these resources to another Argo CD app, delete only the old `Application` objects and never the resources.

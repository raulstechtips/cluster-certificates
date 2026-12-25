# cluster-certificates

Helm chart that supplies the TLS certificates of a cluster.

## Contents

| Resource | Purpose |
| --- | --- |
| Let's Encrypt `ClusterIssuer`s | Sign the public wildcard certificates. They use a DNS record in Cloudflare. |
| Cloudflare token | An `InfisicalStaticSecret` that reads `CLOUDFLARE_API_TOKEN` into the Secret `cloudflare-token-secret`. |
| Internal root CA and intermediate CA | The root signs the intermediate. The intermediate signs the certificates of the databases, Redis and MinIO. Both private keys stay in the release namespace. |
| trust-manager and its `Bundle` | Copy only the public certificate of the root CA (`ca.crt`) to all other namespaces, also to new ones. |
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
| `internalCA.enabled` | `false` | Create the root CA, the intermediate CA and their issuers, and install trust-manager. |
| `internalCA.root.*`, `internalCA.intermediate.*` | see `values.yaml` | Names and lifetimes of the two CAs. |
| `internalCA.issuerName`, `internalCA.sharedSecretName` | see `values.yaml` | Names that other charts use. Do not change them. |
| `internalCA.previousCASecretName` | empty | Secret in the release namespace with an old CA that stays trusted during a change of the root. |
| `wildcardCertificates[]` | `[]` | `name`, `secretName`, `domain` and `issuer`. The certificate contains the domain and `*.<domain>`. |
| `wildcardCertificates[].reflector` | all namespaces | List of namespaces that get a copy of the Secret. |
| `trust-manager.*` | see `values.yaml` | Values of the upstream chart. |

`trust-manager.secretTargets.authorizedSecrets` must contain `internalCA.sharedSecretName`. If it does not, the render fails.

## Internal CA

| CA | Valid | Renews | Private key |
| --- | --- | --- | --- |
| Root | 10 years | 2 years before it expires | Stays the same |
| Intermediate | 1 year | 120 days before it expires | New at each renewal |

Workloads trust only the root. Each server sends its own certificate and the intermediate, so a new intermediate needs no change in the workloads.

A certificate can be valid for longer than the intermediate that signed it. cert-manager does not check this.
Keep the lifetime of the signed certificates shorter than `internalCA.intermediate.renewBefore` (120 days).

Workloads that read the CA file only at startup must restart in the 2 years after the root is renewed.

### Replace the root CA

1. Set `internalCA.previousCASecretName` to the Secret of the old CA, in the same change that adds the new root. All namespaces then trust both.
2. Restart the workloads that read the CA file only at startup.
3. Renew all certificates that `internalCA.issuerName` signs.
4. Remove `internalCA.previousCASecretName`, and restart these workloads again.


If the `Bundle` is deleted, trust-manager removes `ca.crt` from all namespaces, and workloads that mount it cannot start.
To move these resources to another Argo CD app, delete only the old `Application` objects and never the resources.

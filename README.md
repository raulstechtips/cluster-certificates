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

Environment values are in `cluster-config` (`apps/<env>/cluster-certificates.yaml`). Only the internal CA and trust-manager are on by default.

| Value | Default | Function |
| --- | --- | --- |
| `acme.enabled` | `false` | Create the Let's Encrypt issuers. |
| `acme.email`, `acme.dnsZones` | empty | Account email and DNS zones. Required when `acme.enabled` is `true`. |
| `acme.issuers` | production and staging | Name and server of each issuer. |
| `cloudflareToken.enabled` | `false` | Read the Cloudflare token from Infisical. |
| `infisical.*` | see `values.yaml` | Location of the token in Infisical. |
| `internalCA.enabled` | `true` | Create the root CA, the intermediate CA and their issuers, and install trust-manager. |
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

### Rotation

| Event | What happens | What you do |
| --- | --- | --- |
| A certificate renews | cert-manager signs it with the current intermediate. | Nothing, if the server loads new files. If not, restart it. |
| The intermediate renews | It gets a new key. Old certificates stay valid until their own renewal. | Nothing. |
| The root renews | It gets a new end date and keeps its key. All certificates stay valid. | Restart the workloads that read the CA file only at startup, within 2 years. |
| The root needs a new key, for example after a leak | All certificates must be replaced. | Follow the steps below. |

### Give the root CA a new key

All names stay the same. During the change, the workloads trust the old and the new root.
Do the steps in this order. If you skip step 1, 2 or 4, connections fail.

1. Save the public certificate of the current root. The new Secret must contain only `tls.crt`, never the private key.

   ```sh
   kubectl -n cert-manager get secret raulstechtips-root-ca-key-pair -o jsonpath='{.data.tls\.crt}' | base64 -d > /tmp/previous-root-ca.crt
   kubectl -n cert-manager create secret generic raulstechtips-previous-root-ca --from-file=tls.crt=/tmp/previous-root-ca.crt
   ```

2. In `cluster-config`, set `internalCA.previousCASecretName: raulstechtips-previous-root-ca`. After the sync, this command must show both Secret names:

   ```sh
   kubectl get bundle raulstechtips-internal-ca-key-pair -o jsonpath='{.spec.sources[*].secret.name}'
   ```

3. Delete the Secret of the root. cert-manager creates it again with a new key. The shared CA file must then contain 2 certificates:

   ```sh
   kubectl -n cert-manager delete secret raulstechtips-root-ca-key-pair
   kubectl -n cert-manager wait certificate raulstechtips-root-ca --for=condition=Ready
   kubectl -n <namespace> get secret raulstechtips-internal-ca-key-pair -o jsonpath='{.data.ca\.crt}' | base64 -d | grep -c BEGIN
   ```

4. Restart the workloads that read the CA file only at startup. They now trust both roots.
5. Delete the Secret of the intermediate. The new intermediate is signed by the new root. cert-manager does not do this automatically:

   ```sh
   kubectl -n cert-manager delete secret raulstechtips-intermediate-ca-key-pair
   kubectl -n cert-manager wait certificate raulstechtips-intermediate-ca --for=condition=Ready
   ```

6. List all certificates that the intermediate signs. Delete the Secret of each one, and wait until its `Certificate` is ready. Then restart the servers that do not load new files, and after them their clients.

   ```sh
   kubectl get certificate -A -o json | jq -r '.items[] | select(.spec.issuerRef.name == "raulstechtips-internal-ca-issuer") | [.metadata.namespace, .metadata.name, .spec.secretName] | @tsv'
   ```

7. Set `internalCA.previousCASecretName` back to empty. After the sync, the shared CA file contains 1 certificate. Restart the workloads from step 4 again, and delete the saved certificate:

   ```sh
   kubectl -n cert-manager delete secret raulstechtips-previous-root-ca
   ```

If the `Bundle` is deleted, trust-manager removes `ca.crt` from all namespaces, and workloads that mount it cannot start.
To move these resources to another Argo CD app, delete only the old `Application` objects and never the resources.

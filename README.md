# TestRail Helm chart for Kubernetes

![Helm](https://img.shields.io/badge/Helm-3-0F1689?logo=helm&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-chart-326CE5?logo=kubernetes&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp%20Vault-Secrets%20Operator-FFEC6E?logo=vault&logoColor=black)

Deploy [TestRail](https://www.testrail.com/) (Gurock) on Kubernetes, with Cassandra, persistent storage, an HTTPS ingress, and a `config.php` generated from HashiCorp Vault.

> Unofficial chart, not affiliated with or endorsed by TestRail / Gurock. You need your own TestRail license.

## What it deploys

| Component | Resources | Notes |
|---|---|---|
| TestRail (Apache/PHP) | Deployment, Service, Ingress, PVC | Files stored in `/opt/testrail` |
| Cassandra | Deployment, Service, PVC, ConfigMap | The ConfigMap holds a script creating the `testrail` keyspace |
| Secrets | `VaultDynamicSecret`, `VaultStaticSecret` | Generates `config.php` and the Cassandra password |
| MySQL 8 | Deployment, Service, PVC | Development only, off by default (`mysql.modeDev`) |

For anything other than development, use an external MySQL database.

## Prerequisites

- Kubernetes and Helm 3
- [Vault Secrets Operator](https://developer.hashicorp.com/vault/docs/platform/k8s/vso), with a `VaultAuth` resource in the release namespace (the chart does not create it)
- A Vault KV v2 secret with the MySQL password and the Cassandra password
- An ingress controller, and cert-manager if you keep the default annotations
- A storage class supporting `ReadWriteMany` (defaults: `longhorn` and `longhorn-retain`)
- Existing PersistentVolumes with the names set in `pvc.*.persistentVolumeName`. The chart only creates the claims

## Install

1. Store the passwords in Vault:

   ```sh
   vault kv put vault-mount/pathto mysqlpass='...' cassandrapass='...'
   ```

2. Create `my-values.yaml`:

   ```yaml
   testrail:
     testrail:
       image:
         tag: "7.0"
     # Required: the Cassandra deployment reads its settings from here
     cassandra:
       replicas: 1
       image:
         repository: testrail/cassandra
         tag: latest        # pin a version for real use
     ingress:
       host: testrail.example.com
       ingressClassName: nginx
       secretName: testrail-tls
       annotations:
         cert-manager.io/cluster-issuer: my-issuer
         cert-manager.io/common-name: testrail.example.com

   configphpSecret:
     vaultMount: vault-mount
     vaultStaticSecretPath: pathto
     vaultDynamicSecretPath: data/pathto   # same secret, prefixed with data/
     vaultAuthRef: vault-auth
     dbHostname: "mysql.example.com:3306"
     dbDatabase: testrail
     dbUsername: testrail
     modeDebug: false       # required unless deployDebug and deployDebugTask are set

   pvc:
     cassandra:
       storageRequest: 10Gi # adjust to your needs
     opt:
       storageRequest: 10Gi
   ```

3. Install:

   ```sh
   git clone https://github.com/raschidb/gurock-testrail-helm.git
   cd gurock-testrail-helm
   helm install testrail ./testrail -n testrail --create-namespace -f my-values.yaml
   ```

With another release name, set `configphpSecret.cassandraHostname` to the name of the Cassandra service.

## Main values

| Key | Default | Description |
|---|---|---|
| `testrail.replicas` | `1` | TestRail replicas |
| `testrail.testrail.image.repository` / `.tag` | `testrail/apache` / `7.0` | TestRail image |
| `testrail.cassandra.*` | *not set, required* | Cassandra `replicas` and `image` |
| `testrail.ingress.enabled` | `true` | Create the ingress |
| `testrail.ingress.host` / `.path` | `testrail.company.com` / `/` | Public URL |
| `testrail.ingress.tls` / `.secretName` | `true` / `testrail-secret` | TLS and certificate secret |
| `configphpSecret.vaultMount` | `vault-mount` | Vault KV v2 mount |
| `configphpSecret.vaultStaticSecretPath` | `pathto` | Secret path |
| `configphpSecret.vaultDynamicSecretPath` | `data/pathto` | Same path with `data/`, because this resource reads the raw KV v2 API path |
| `configphpSecret.vaultAuthRef` | `vault-auth` | Existing `VaultAuth` |
| `configphpSecret.vaultMysqlSecretKey` | `mysqlpass` | MySQL password key |
| `configphpSecret.vaultCassandraSecretKey` | `cassandrapass` | Cassandra password key |
| `configphpSecret.dbHostname` | `bdd_host:3310` | MySQL `host:port` |
| `configphpSecret.modeDebug` | `true` | If `true`, also set `deployDebug` and `deployDebugTask` to `"true"` or `"false"` |
| `pvc.cassandra.*` / `pvc.opt.*` | see `values.yaml` | Storage class, size, PersistentVolume name |
| `svc.ports` | `8000` → `80` | TestRail service. Keep port `8000`: the ingress uses it |
| `mysql.modeDev` | `false` | Deploy a development MySQL 8 |
| `mysql.dumpPath` | `path_to/dump` | Absolute directory on the node, holding the SQL dump to load |

## Development database

With `mysql.modeDev: true`, set `configphpSecret.dbHostname` to `testrail-mysql-service:3306` (for a release named `testrail`), and store in Vault the same password as `mysql.mysql8.env.mysqlPassword`. Change the default passwords: they are stored in clear text in the Deployment.

## Known limitations

- `testrail.cassandra` must be set, and `modeDebug` disabled or completed, or the templates fail to render.
- The security contexts in `values.yaml` sit under `testrail.ingress` and are not applied to the pods.
- No probes and no resource requests or limits.
- Pods are not restarted automatically when a Vault secret changes.
- One release per namespace: some secret names are fixed.

## Uninstall

```sh
helm uninstall testrail -n testrail
```

This also deletes the PersistentVolumeClaims. Whether the data survives depends on the reclaim policy of your volumes: back up first.

# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy, and Helm

## Overview

Extended the Task 2 FastAPI and MySQL application by splitting MySQL into one write server and two read replicas. Added MySQL replication, restricted database access with a NetworkPolicy, created a restricted Kubernetes user, and deployed the application using Helm.

## Architecture

```text
                       NGINX Ingress
                            |
                     webapp-api Service
                            |
                   FastAPI Deployment
                       2 -> 3 replicas
                       /           \
                    Writes         Reads
                      |              |
                mysql-write      mysql-read
                 1 source        2 replicas
                      \              /
                       MySQL replication
                              |
                          mysql-pvc
                              |
                           mysql-pv
                              |
                 /data/webapp-mysql
                     on minikube-m02
```

The `mysql-allow-app` NetworkPolicy allows TCP port `3306` only from the application Pods and MySQL Pods. This permits application connections and replication while blocking unrelated Pods.

## Environment

| Item | Configuration |
|---|---|
| OS | Ubuntu 24.04.4 LTS |
| Container engine | Docker 29.1.3 |
| Kubernetes | Minikube v1.37.0, three nodes |
| CNI | Calico |
| Ingress | NGINX |
| Namespace | `webapp-stack` |
| Helm chart / release | `webapp-stack` / `webapp` |

## Images

Built and loaded the Task 3 images into Minikube while keeping the Task 2 images:

```bash
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image ls
```

The application uses `MYSQL_WRITE_HOST` and `MYSQL_READ_HOST`. The MySQL image runs as either `source` or `replica`, depending on `MYSQL_ROLE`.

## Kubernetes Resources

All namespaced resources are in `webapp-stack`. The PersistentVolume is cluster-scoped.

| Resource | Name | Configuration |
|---|---|---|
| Secret | `mysql-secret` | MySQL root, application, and replication credentials |
| ConfigMap | `webapp-config` | Application settings and separate write/read Service names |
| PV / PVC | `mysql-pv` / `mysql-pvc` | 2Gi, `hostPath`, bound to `minikube-m02` |
| Write Deployment / Service | `mysql-write` | One source replica, port 3306 |
| Read Deployment / Service | `mysql-read` | Two read replicas, port 3306 |
| App Deployment / Service | `webapp-api` | Two replicas by default; port 80 to 8000 |
| Ingress | `webapp-ingress` | NGINX routes `/` to `webapp-api` |
| NetworkPolicy | `mysql-allow-app` | Allows MySQL ingress from app and MySQL Pods |

The write server mounts the PVC using `subPath: write`. Each read replica uses `subPathExpr: read/$(POD_NAME)`, giving every MySQL Pod its own data directory on `minikube-m02`.

## User and RBAC

Created the Kubernetes client identity `dev-user` with group `webapp-devs`, using a client certificate signed by the cluster CA. Its kubeconfig context is `dev-user@k8s-lab`, with `webapp-stack` as the default namespace.

- `webapp-developer` Role and `webapp-developer-binding` RoleBinding grant the required permissions inside `webapp-stack`.
- `pv-manager` ClusterRole and `pv-manager-binding` ClusterRoleBinding grant access to PersistentVolumes, which are cluster-scoped.
- The user can create resources in the task namespace and manage PVs, but cannot list cluster nodes.

The private key and certificate files under `certificates/` are local credentials and must not be committed to Git.

## Helm

Created the `webapp-stack` chart and copied the task manifests into `webapp-stack/templates/`. The original YAML files remain in `manifests/`.

The chart values configure the replica counts, image repositories and tags, and PV/PVC sizes:

| Setting | Default |
|---|---|
| `webapp-api` replicas | 2 |
| `mysql-write` replicas | 1 |
| `mysql-read` replicas | 2 |
| App image | `webapp-api:task3` |
| MySQL image | `webapp-mysql:task3` |
| PV / PVC size | 2Gi / 2Gi |

Validated and installed the release as `dev-user`:

```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack
helm install webapp ./webapp-stack -n webapp-stack
helm list -n webapp-stack
```

The release reached `deployed` status. For local application access, the Ingress Controller was port-forwarded using the administrator context:

```bash
kubectl --context minikube port-forward \
  -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

The application was tested at `http://localhost:8080`.

## Verification

All 15 checks from the task instructions were completed. Screenshots are stored in `assets/`.

### 1. User identity

`kubectl auth whoami` returned `dev-user` and group `webapp-devs`.

![Verification 1 — User identity](assets/v1.png)

### 2. Permissions

Confirmed that `dev-user` can create Ingresses in `webapp-stack` and PersistentVolumes at cluster scope.

![Verification 2 — Permissions](assets/v2.png)

### 3. Restricted cluster access

`kubectl get nodes` returned `Forbidden` for `dev-user`.

![Verification 3 — Cluster access forbidden](assets/v3.png)

### 4. Helm release

`helm list -n webapp-stack` showed release `webapp` with status `deployed`.

![Verification 4 — Helm release](assets/v4.png)

### 5. Kubernetes objects

Confirmed the three Deployments, three Services, PVC, Secret, ConfigMap, Ingress, and NetworkPolicy were created.

![Verification 5 — Kubernetes objects](assets/v5.png)

### 6. Replicas and images

Confirmed `webapp-api` 2/2, `mysql-write` 1/1, and `mysql-read` 2/2, all using the `task3` images.

![Verification 6 — Replicas and images](assets/v6.png)

### 7. MySQL data directories

Confirmed the `write/` directory and separate `read/` directories for both read replicas on `minikube-m02`.

![Verification 7 — MySQL data directories](assets/v7.png)

### 8. Replication status

Both `Replica_IO_Running` and `Replica_SQL_Running` reported `Yes`.

![Verification 8 — Replication status](assets/v8.png)

### 9. Read-only replicas

A database creation attempt on a read replica returned MySQL error `1290` because `--super-read-only` is enabled.

![Verification 9 — Read-only replica](assets/v9.png)

### 10. Application configuration

Confirmed `MYSQL_WRITE_HOST=mysql-write` and `MYSQL_READ_HOST=mysql-read`; the old `MYSQL_HOST` variable was absent.

![Verification 10 — Application configuration](assets/v10.png)

### 11. Application information

The `/api/info` endpoint reported version `task3`, `write_db.read_only: 0`, and `read_db.read_only: 1`.

![Verification 11 — Application information](assets/v11.png)

### 12. Application write and read

Created message ID `3` through `mysql-write` and retrieved it through a `mysql-read` replica.

![Verification 12 — Application write and read](assets/v12.png)

### 13. App-to-MySQL connectivity

A connection from the application Pod to `mysql-write:3306` succeeded and printed `connected`.

![Verification 13 — App-to-MySQL connectivity](assets/v13.png)

### 14. NetworkPolicy

A temporary unrelated Pod could not connect to `mysql-write:3306`; the connection timed out as expected.

![Verification 14 — NetworkPolicy](assets/v14.png)

### 15. Helm values update

Used `helm upgrade` to set `replicas.webappApi=3`. The `webapp-api` Deployment reached `3/3` Ready.

![Verification 15 — Helm values update](assets/v15.png)

## Project Files

```text
Task-3/
├── README.md
├── .gitignore
├── rbac.yaml
├── certificates/          # local certificate files; do not commit
├── manifests/             # original Kubernetes YAML files
├── webapp/                # provided application and Dockerfile
├── mysql/                 # provided MySQL image and initialization files
├── webapp-stack/          # Helm chart and templates
└── assets/                # verification screenshots v1.png–v15.png
```

## Cleanup

Kept the Minikube cluster, Task 2 and Task 3 images, Helm chart, and release for the next course task. The final Helm upgrade leaves `webapp-api` running with three replicas.
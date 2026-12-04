# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy, and Helm

## Overview

Extended the Task 2 FastAPI and MySQL application by separating database writes and reads, enabling MySQL replication, restricting database access with a NetworkPolicy, and packaging the application stack as a Helm chart.

The stack runs in the existing `webapp-stack` namespace on a three-node Minikube cluster. A new Kubernetes client identity, `dev-user`, deploys the Helm release using namespace-scoped permissions plus a separate cluster-scoped permission for the PersistentVolume.

The MySQL write server (`mysql-write`) is the replication source. Two read-only replicas (`mysql-read`) receive changes from it. The FastAPI application sends write requests to the write Service and read requests to the read Service.

## Architecture

```text
                         kubectl / Helm
                              |
                         dev-user identity
                              |
                   Kubernetes API Server
                              |
                    RBAC: Role + RoleBinding
                    ClusterRole for PV access
                              |
                         Helm release
                         webapp-stack
                              |
                    Namespace: webapp-stack
                              |
             +----------------+----------------+
             |                                 |
       NGINX Ingress                      NetworkPolicy
             |                         mysql-allow-app
       webapp-ingress                           |
             |                         TCP 3306 allowed
       Service: webapp-api             from app and MySQL Pods
             |
       FastAPI Deployment
       2 replicas by default
       3 after Helm verification
             |
       +-----+----------------+
       |                      |
    Writes                   Reads
       |                      |
 Service:                 Service:
 mysql-write              mysql-read
       |                      |
 mysql-write              mysql-read
 1 source Pod              2 replica Pods
       |                      ^
       +---- MySQL replication+
       |
    mysql-pvc
       |
     mysql-pv
       |
 /data/webapp-mysql on minikube-m02
   ├── write/
   └── read/<read-pod-name>/
```

The NetworkPolicy selects MySQL Pods and permits incoming TCP traffic on port `3306` only from the application Pods and other MySQL Pods. This allows application database connections and MySQL replication while blocking unrelated Pods.

## Environment

| Item | Configuration |
|---|---|
| Host OS | Ubuntu 24.04.4 LTS |
| Container engine / Minikube driver | Docker Engine / Docker driver |
| Kubernetes | Minikube, v1.37.0 |
| Cluster | 3 nodes: `minikube`, `minikube-m02`, `minikube-m03` |
| CNI | Calico |
| Ingress controller | NGINX (`ingress-nginx`) |
| Namespace | `webapp-stack` (retained from Task 2) |
| Helm chart / release | `webapp-stack` / `webapp` |

Calico was checked before deploying the NetworkPolicy. All three `calico-node` Pods were ready. The existing NGINX Ingress Controller was retained from Task 2.

## Application Images

Built the provided Task 3 Dockerfiles and loaded the new images into Minikube. The Task 2 images were kept alongside the new tags.

```bash
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql

minikube image load webapp-api:task3
minikube image load webapp-mysql:task3

minikube image ls
```

The Task 3 application uses `MYSQL_WRITE_HOST` and `MYSQL_READ_HOST` instead of the Task 2 `MYSQL_HOST` variable. The MySQL image supports two roles through `MYSQL_ROLE`: `source` for the write server and `replica` for the read servers. The Deployments use `imagePullPolicy: IfNotPresent`.

## Identity and RBAC

### Client identity

Created a client private key and certificate signing request for:

- Common Name (CN): `dev-user`
- Organization (O): `webapp-devs`

The Kubernetes `CertificateSigningRequest` named `dev-user` used the `kubernetes.io/kube-apiserver-client` signer and `client auth` usage. It was approved by the cluster administrator, and the signed certificate was added to the local kubeconfig.

Kubernetes authenticates this identity from the client certificate; there is no separate Kubernetes `User` object to create. The certificate subject maps `CN` to the username and `O` to the group.

### Permissions

The following RBAC resources were created in `rbac.yaml`:

| RBAC resource | Scope | Purpose |
|---|---|---|
| `webapp-developer` Role | `webapp-stack` | Grants namespace-level access to the resources listed below |
| `webapp-developer-binding` RoleBinding | `webapp-stack` | Binds the Role to user `dev-user` |
| `pv-manager` ClusterRole | Cluster | Grants the required access to PersistentVolumes, which are cluster-scoped |
| `pv-manager-binding` ClusterRoleBinding | Cluster | Binds `pv-manager` to user `dev-user` |

The `webapp-developer` Role grants:

| Resources | Verbs |
|---|---|
| `pods`, `services`, `configmaps`, `secrets`, `persistentvolumeclaims` | All |
| `deployments`, `replicasets` (`apps`) | All |
| `networkpolicies`, `ingresses` (`networking.k8s.io`) | All |
| `pods/log` | `get` |
| `pods/exec`, `pods/attach`, `pods/portforward` | `get`, `create` |
| `events`, `endpoints` | `get`, `list`, `watch` |

The kubeconfig contains:

| kubeconfig entry | Name |
|---|---|
| Cluster | `k8s-lab` |
| User | `dev-user` |
| Context | `dev-user@k8s-lab` |
| Default namespace | `webapp-stack` |

The client certificate and key were embedded in the kubeconfig. The context `dev-user@k8s-lab` was made the current context for the application deployment and verification checks. Administrator access was used only for cluster-scoped setup and the host-level storage check.

**Security note:** The private key and local certificate material under `certificates/` must not be committed to Git. Keep the private key protected and exclude the certificate working files from version control with `.gitignore`.

## Kubernetes Resources

All namespaced resources are deployed in `webapp-stack`. The PersistentVolume is cluster-scoped.

| Resource | Name | Configuration |
|---|---|---|
| Secret | `mysql-secret` | Four keys: root password, application user, application password, and replication password |
| ConfigMap | `webapp-config` | Application title/environment, write and read Service names, MySQL port, and database name |
| PersistentVolume | `mysql-pv` | 2Gi, ReadWriteOnce, `hostPath`, `Retain`, storage class `manual`, node affinity to `minikube-m02` |
| PersistentVolumeClaim | `mysql-pvc` | 2Gi, ReadWriteOnce, bound to `mysql-pv` |
| MySQL write Deployment | `mysql-write` | One replica, `Recreate` strategy, image `webapp-mysql:task3`, role `source` |
| MySQL write Service | `mysql-write` | ClusterIP, port 3306, selects `app=mysql` and `role=write` |
| MySQL read Deployment | `mysql-read` | Two replicas, image `webapp-mysql:task3`, role `replica` |
| MySQL read Service | `mysql-read` | ClusterIP, port 3306, selects `app=mysql` and `role=read` |
| FastAPI Deployment | `webapp-api` | Two replicas by default, image `webapp-api:task3`, container port 8000 |
| FastAPI Service | `webapp-api` | ClusterIP, port 80 targeting port 8000 |
| Ingress | `webapp-ingress` | NGINX, `/` path with `Prefix` matching, routes to `webapp-api` |
| NetworkPolicy | `mysql-allow-app` | Ingress policy for MySQL Pods, TCP port 3306 |

The Helm chart creates these resources. The namespace itself is not included in the chart because `webapp-stack` already exists from Task 2.

### Configuration and credentials

The `webapp-config` ConfigMap provides:

- `APP_TITLE`
- `APP_ENV`
- `MYSQL_WRITE_HOST=mysql-write`
- `MYSQL_READ_HOST=mysql-read`
- `MYSQL_PORT=3306`
- `MYSQL_DATABASE=webapp`

The old `MYSQL_HOST` key was removed. The `mysql-secret` Secret provides the MySQL root password, application database credentials, and replication password. The Deployments reference Secret values through `secretKeyRef`.

### Persistent storage and MySQL data directories

The PV uses the host directory `/data/webapp-mysql` on `minikube-m02`. Node affinity ensures that all three MySQL Pods using the shared `mysql-pvc` are scheduled on the node that owns this `hostPath` directory.

The write server mounts the PVC at `/var/lib/mysql` with `subPath: write`. Each read replica mounts a separate directory using `subPathExpr: read/$(POD_NAME)`. This gives the primary and each replica independent MySQL data directories while using the same PVC.

The PV uses the `Retain` reclaim policy. The PVC binds to `mysql-pv` with storage class `manual`.

### MySQL replication

The `mysql-write` Deployment runs one source server with `MYSQL_ROLE=source`. It initializes the application database and application user and provides the replication account `repl`.

The `mysql-read` Deployment runs two replicas with `MYSQL_ROLE=replica` and `MYSQL_SOURCE_HOST=mysql-write`. Each replica receives its Pod name and IP through the Downward API. The read Deployment does not receive the application database initialization variables; it copies the source database through replication.

Replication was checked with:

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"'
```

Both `Replica_IO_Running` and `Replica_SQL_Running` reported `Yes`. A separate `CREATE DATABASE test` attempt on a read replica returned MySQL error `1290` because the server runs with `--super-read-only`.

### Application Deployment

The FastAPI Deployment uses `webapp-api:task3`. It receives the updated ConfigMap through `envFrom` and the application username/password from the Secret. The app's write connection uses `mysql-write`; its read connection uses `mysql-read`.

The application exposes `/api/info` and `/api/messages`. The information endpoint reported `read_only: 0` for the write server and `read_only: 1` for the read server. The POST endpoint wrote the test message to the write server, and the GET endpoint returned it from a read replica.

### NetworkPolicy

`mysql-allow-app` selects Pods labeled `app=mysql` and applies an Ingress policy. It allows TCP port `3306` from:

- Pods labeled `app=webapp-api` (the FastAPI application).
- Pods labeled `app=mysql` (the MySQL servers, for replication).

A temporary `nettest` Pod with no matching application/MySQL label was unable to connect to `mysql-write:3306`; the connection timed out as expected.

## Helm Chart

Created the `webapp-stack` Helm chart and copied the Kubernetes manifests into its `templates/` directory. The original files were retained separately in `manifests/` as the source/reference manifests.

The chart uses the following defaults in `values.yaml`:

| Value | Default |
|---|---|
| `replicas.webappApi` | `2` |
| `replicas.mysqlWrite` | `1` |
| `replicas.mysqlRead` | `2` |
| `images.webappApi.repository` / `tag` | `webapp-api` / `task3` |
| `images.mysql.repository` / `tag` | `webapp-mysql` / `task3` |
| `storage.pv.size` | `2Gi` |
| `storage.pvc.size` | `2Gi` |

The templates use `.Values` for replica counts, image names/tags, and storage sizes. Namespaced resources use `.Release.Namespace`; the PersistentVolume has no namespace because it is cluster-scoped.

The chart was validated and installed with:

```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack

# Run with the dev-user@k8s-lab context selected
helm install webapp ./webapp-stack -n webapp-stack

helm list -n webapp-stack
helm status webapp -n webapp-stack
```

`helm lint` completed with zero chart failures, `helm template` rendered the expected Kubernetes objects, and release `webapp` reached `deployed` status.

### Helm values update

As the final check, the application replica count was increased from the default of two to three through Helm:

```bash
helm upgrade webapp ./webapp-stack \
  -n webapp-stack \
  --set replicas.webappApi=3

kubectl get deploy webapp-api -n webapp-stack
```

The Deployment reported `READY 3/3`. The chart's default remains two replicas in `values.yaml`; the deployed release currently has the override of three replicas from this verification. To restore the original release revision and default configuration, use:

```bash
helm rollback webapp 1 -n webapp-stack
```

## Application Access

The Ingress Controller was exposed locally with the administrator context because `dev-user` does not have permission to port-forward in the `ingress-nginx` namespace:

```bash
kubectl --context minikube port-forward \
  -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

The port-forward command was kept running in a separate terminal. The application was accessed at `http://localhost:8080` and tested with:

```bash
curl -sS http://localhost:8080/api/info | python3 -m json.tool

curl -sS -X POST http://localhost:8080/api/messages \
  -H "Content-Type: application/json" \
  -d '{"author":"student","content":"hello"}' | python3 -m json.tool

curl -sS http://localhost:8080/api/messages | python3 -m json.tool
```

The final POST created message ID `3`. The GET response returned that message and identified a `mysql-read` Pod in the `served_by` field.

## Verification Evidence

All 15 verification checks from the task instructions were completed. Screenshots are stored in `assets/` and use the same `v1.png` through `v15.png` naming convention as the previous tasks.

### 1. User identity

Confirmed that `kubectl auth whoami` reports user `dev-user` and group `webapp-devs`.

```bash
kubectl auth whoami
```

![Verification 1 — User identity](assets/v1.png)

### 2. Permissions inside the namespace and for PVs

Confirmed that `dev-user` can create Ingresses in `webapp-stack` and PersistentVolumes at cluster scope.

```bash
kubectl auth can-i create ingresses -n webapp-stack
kubectl auth can-i create persistentvolumes
```

Both commands returned `yes`.

![Verification 2 — Permissions allowed](assets/v2.png)

### 3. No access to cluster nodes

Confirmed that `dev-user` cannot list cluster nodes. `kubectl get nodes` returned `Forbidden`, demonstrating that the user does not have general cluster-wide read access.

```bash
kubectl get nodes
```

![Verification 3 — Cluster access forbidden](assets/v3.png)

### 4. Helm release deployed

Confirmed that Helm lists release `webapp` in namespace `webapp-stack` with status `deployed`. The release was installed as `dev-user`.

```bash
helm list -n webapp-stack
helm status webapp -n webapp-stack
```

![Verification 4 — Helm release](assets/v4.png)

### 5. Kubernetes objects created

Confirmed that the chart created the three Deployments, three Services, `mysql-pvc`, `mysql-secret`, `webapp-config`, `webapp-ingress`, and `mysql-allow-app`.

```bash
kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack
```

![Verification 5 — Kubernetes objects](assets/v5.png)

### 6. Deployment replicas and images

Confirmed the default Deployment replica counts and Task 3 image tags: `webapp-api` 2/2, `mysql-write` 1/1, and `mysql-read` 2/2. The API was scaled to 3/3 in Verification 15.

```bash
kubectl get deploy -n webapp-stack -o wide
```

![Verification 6 — Deployment replicas and images](assets/v6.png)

### 7. MySQL data directories

Checked the hostPath data directory on `minikube-m02`. It contains `write/` and `read/`, with one separate subdirectory for each read replica Pod.

```bash
minikube ssh -n minikube-m02 -- \
  ls /data/webapp-mysql /data/webapp-mysql/read
```

![Verification 7 — MySQL data directories](assets/v7.png)

### 8. MySQL replication status

Confirmed that both replication threads were running on a read replica:

- `Replica_IO_Running: Yes`
- `Replica_SQL_Running: Yes`

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"'
```

![Verification 8 — Replication status](assets/v8.png)

### 9. Read replicas reject writes

Attempted to create a database on a read replica. MySQL returned error `1290` because `--super-read-only` is enabled.

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE test"'
```

![Verification 9 — Read-only replica](assets/v9.png)

### 10. Application environment variables

Confirmed that the application receives `MYSQL_WRITE_HOST=mysql-write` and `MYSQL_READ_HOST=mysql-read`, and that the old `MYSQL_HOST` variable is absent.

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- env
```

![Verification 10 — Application configuration](assets/v10.png)

### 11. Application information endpoint

Confirmed that `/api/info` reports version `task3`, `write_db.read_only` as `0`, and `read_db.read_only` as `1`.

```bash
curl -sS http://localhost:8080/api/info | python3 -m json.tool
```

![Verification 11 — Application information](assets/v11.png)

### 12. Write and read through separate Services

Sent a POST request with author `student` and content `hello`. The application wrote the message to `mysql-write` and returned ID `3`. The GET request returned the message from a `mysql-read` Pod through the `served_by` field.

```bash
curl -sS -X POST http://localhost:8080/api/messages \
  -H "Content-Type: application/json" \
  -d '{"author":"student","content":"hello"}' | python3 -m json.tool

curl -sS http://localhost:8080/api/messages | python3 -m json.tool
```

![Verification 12 — Application write and read](assets/v12.png)

### 13. Application connectivity to MySQL

Confirmed that a Python socket opened a TCP connection from the application Pod to the `mysql-write` Service on port `3306`.

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- python -c \
  "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"
```

The command printed `connected`.

![Verification 13 — Application to MySQL connectivity](assets/v13.png)

### 14. NetworkPolicy blocks unrelated Pods

Created a temporary BusyBox Pod without the allowed application/MySQL labels and attempted to connect to `mysql-write:3306`. The connection timed out, confirming that the NetworkPolicy blocks unrelated Pods.

```bash
kubectl run nettest -n webapp-stack \
  --rm -it --restart=Never \
  --image=busybox:1.36 \
  -- nc -zv -w 3 mysql-write 3306
```

![Verification 14 — NetworkPolicy blocks other Pods](assets/v14.png)

### 15. Helm values update

Used `helm upgrade` to change `replicas.webappApi` from the default of two to three. The `webapp-api` Deployment reached `READY 3/3`.

```bash
helm upgrade webapp ./webapp-stack \
  -n webapp-stack \
  --set replicas.webappApi=3

kubectl get deploy webapp-api -n webapp-stack
```

![Verification 15 — Helm replica update](assets/v15.png)

## Project Files

```text
Task-3/
├── README.md
├── .gitignore
├── rbac.yaml
├── certificates/                 # local client certificate files; do not commit
├── manifests/
│   ├── configmap.yaml
│   ├── ingress.yaml
│   ├── mysql-read.yaml
│   ├── mysql-write.yaml
│   ├── networkpolicy.yaml
│   ├── secret.yaml
│   ├── storage.yaml
│   └── webapp-api.yaml
├── webapp/                       # provided Task 3 application and Dockerfile
├── mysql/                        # provided Task 3 MySQL image and initialization files
├── webapp-stack/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── configmap.yaml
│       ├── ingress.yaml
│       ├── mysql-read.yaml
│       ├── mysql-write.yaml
│       ├── networkpolicy.yaml
│       ├── secret.yaml
│       ├── storage.yaml
│       └── webapp-api.yaml
└── assets/
    ├── v1.png
    ├── v2.png
    ├── v3.png
    ├── v4.png
    ├── v5.png
    ├── v6.png
    ├── v7.png
    ├── v8.png
    ├── v9.png
    ├── v10.png
    ├── v11.png
    ├── v12.png
    ├── v13.png
    ├── v14.png
    └── v15.png
```

The Kubernetes YAML files in `manifests/` are retained as the original reference manifests. Helm installs the corresponding templated copies from `webapp-stack/templates/`. The chart contains the Secret, ConfigMap, PV, PVC, both MySQL Deployments and Services, the application Deployment and Service, the NetworkPolicy, and the Ingress.

## Cleanup

The Minikube cluster, Task 2 and Task 3 images, Helm chart, and deployed release were kept for the next course task. The current Helm release includes the Verification 15 override, so `webapp-api` is running with three replicas.

To restore the original two-replica application configuration before continuing, roll back to the initial Helm revision:

```bash
helm rollback webapp 1 -n webapp-stack
```

To remove the release when it is no longer needed:

```bash
helm uninstall webapp -n webapp-stack
```

## Submission

1. Keep this `Task-3` folder inside the **Kubernetes Course Tasks** repository.
2. Include the README, RBAC manifest, source folders, reference manifests, Helm chart, and verification screenshots.
3. Do not commit the private client key or local certificate working files. Add the following entries to `Task-3/.gitignore` before pushing the repository:

   ```gitignore
   certificates/*.key
   certificates/*.csr
   certificates/*.crt
   ```

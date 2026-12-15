# Container & Kubernetes Home Lab (LFS162)


Hands-on lab environment exploring container runtimes (**Docker** and **Podman**) and local **Kubernetes** orchestration using **kind** on **Ubuntu 24.04**.

## Environment & Stack
* **Host OS:** Ubuntu 24.04 LTS (VM)
* **Container Engines:** Docker Engine, Podman
* **Orchestration:** Kubernetes via `kind` + `kubectl`

## Lab Phases

### 1. Docker Installation & Container Lifecycle
* Installed Docker Engine and configured non-root access via the `docker` group.
* Verified container execution (`hello-world`), interactive vs. detached container sessions (`ubuntu`), and background attachment (`Ctrl+P`, `Ctrl+Q`).
* Deployed an `nginx` web server mapped to host port `8080`, injected a custom `index.html` via `docker container cp`, verified via `curl localhost:8080`, and pruned stopped containers.

### 2. Custom Image Management
* Pulled images from both Docker Hub (`alpine`) and external registries (`gcr.io/google-samples/hello-app:2.0`).
* Built a custom `nginx:version1` image using [`docker/Dockerfile`](docker/Dockerfile) and [`docker/index.html`](docker/index.html).
* Deployed the custom image on port `8081` and reclaimed disk space with `docker image prune -a`.

### 3. Migrating from Docker to Podman
* Purged Docker Engine packages and removed `/var/lib/docker` and `/var/lib/containerd`.
* Installed **Podman** via `apt` and rebuilt the same custom `nginx` image (`localhost/nginx:podman`) using the existing `Dockerfile` to validate CLI compatibility.

### 4. Local Kubernetes Cluster with `kind`
* Reinstalled Docker as the node runtime prerequisite for `kind`.
* Installed `kubectl` and `kind`, provisioned a local single-node cluster (`kind create cluster`), and verified default namespaces (`kubectl get ns`).
* Deployed a 2-replica `nginx` application using [`k8s/webapp.yaml`](k8s/webapp.yaml).
* Exposed the deployment locally via `kubectl port-forward deploy/webapp 8080:80` and verified HTTP response with `curl`.

## Validation & Proof of Work
**Custom Docker Image Build (nginx:version1):**
<img width="1502" height="454" alt="Screenshot 2026-12-11 150754" src="https://github.com/user-attachments/assets/b942011a-01f8-4f9d-abad-012e42aa614b" />
**Podman Container Execution (hello-world):**
<img width="1340" height="731" alt="Screenshot 2026-12-11 151706" src="https://github.com/user-attachments/assets/416b4e76-fd2b-4537-ba9f-ef29af6c93c7" />

```text
$ kubectl get deployments
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
webapp   2/2     2            2           89s
```

## Troubleshooting & Lessons Learned
* **Docker vs. Podman:** Podman runs daemonless and supports rootless containers out of the box while maintaining near-identical CLI syntax to Docker.
* **Dockerfile Syntax:** Ensuring explicit source paths in `COPY` instructions and proper JSON-array syntax in `CMD` prevents build and runtime errors.
* **Networking:** Docker maps container ports directly to the host (`-p 8080:80`), whereas local `kind` Kubernetes deployments use `kubectl port-forward` to tunnel traffic from `localhost` to a pod.

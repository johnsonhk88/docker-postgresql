# docker postgresql

## how to use docker simple version

Here is a standard, robust docker-compose.yml example for setting up a PostgreSQL database. It includes data persistence, which is critical so you don't lose your data when the container stops.

The **docker-compose.yml** File
Create a file named docker-compose.yml in your project directory and paste the following code:


### How It Works
- **image:** postgres:16: Pulls the official PostgreSQL image. Pinning a specific major version (like 16) instead of using latest is a best practice to prevent unexpected breaking changes during updates.

- **restart:** unless-stopped: Ensures the database automatically restarts if it crashes or if your computer reboots, unless you manually stop it.

- **environment:** These variables initialize the database on its first run.

    - POSTGRES_USER: Creates the default superuser.

    - POSTGRES_PASSWORD: Sets the password for that user.

    - POSTGRES_DB: Creates a default database for your application to use right away.

- **ports:** Maps port 5432 on your host machine to port 5432 inside the container. This allows external tools (like DBeaver or your local app) to connect to localhost:5432.

- **volumes:** Maps a named Docker volume (postgres_data) to the container's internal data directory (/var/lib/postgresql/data). This guarantees your tables and data survive even if the container is destroyed.



## with pgadm version

#### Key Additions
- ports: - "8080:80": This means you can access the pgAdmin interface by going to http://localhost:8080 in your web browser.

- PGADMIN_DEFAULT_EMAIL & PASSWORD: These are the credentials you will use to log into the web interface itself.

- depends_on: This tells Docker to start the Postgres container before starting pgAdmin, ensuring the database is ready when the UI attempts to connect.

### How to Connect pgAdmin to Postgres
Once you run docker compose up -d and log in at localhost:8080, follow these steps to link the two:

1.  Add New Server: Click "Add New Server".

2. General Tab: Give it a name (e.g., "Local Dev").

3. Connection Tab:
    - Host name/address: Use postgres (the name of the service in the YAML file), not localhost. Since they are in the same Docker network, they talk to each other using service names.
    - Port: 5432
    - Maintenance database: my_app_db
    - Username: my_user
    - Password: my_super_secret_password
4. Save: You’re in!


-------------------------------------------------



## Commands to Run It
Open your terminal in the same directory as your docker-compose.yml file and use these commands:

1. Start the database in the background:

```Bash
# simple version 
docker compose -f docker-compose-simple.yml up -d 

# pgadm version 
docker compose -f docker-compose-pgadm.yml up -d 
```
2. View the logs (to check for errors or see when it's ready):

```Bash
docker compose logs -f
```

3. Stop the database:

```Bash
docker compose down
```

*Note: If you use the older Docker Compose standalone binary, your command will be docker-compose (with a hyphen) instead of docker compose (with a space).


## Kubernetes Deployment

Kubernetes manifests are in the `k8s/` directory using a dedicated `postgres` namespace.

### Prerequisites: Local Kubernetes Cluster

If you don't have a Kubernetes cluster, install MicroK8s (Canonical's lightweight K8s) on Ubuntu:

```bash
# 1. Install MicroK8s
sudo snap install microk8s --classic

# 2. Add your user to the microk8s group
sudo usermod -aG microk8s $USER
newgrp microk8s

# 3. Wait for it to be ready
microk8s status --wait-ready

# 4. Enable DNS and storage addons
microk8s enable dns
microk8s enable hostpath-storage

# 5. Create a kubectl alias
sudo snap alias microk8s.kubectl kubectl

# 6. Verify the cluster
kubectl get nodes
```

> **Note:** These steps assume Ubuntu 24.04 with Docker already installed. For other distributions or if Docker is not installed, see the [MicroK8s docs](https://microk8s.io/docs).

### Quick Start (Simple PostgreSQL)

```Bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/postgres-secret.yaml
kubectl apply -f k8s/postgres-service.yaml
kubectl apply -f k8s/postgres-statefulset.yaml

# Check progress
kubectl -n postgres get pods -w

# The postgres service is exposed as NodePort on port 30032.
# Get your node IP and connect DBeaver to <node-ip>:30032
kubectl get nodes -o wide
```

### Alternative: Connect via Port-Forward

If you prefer not to use NodePort, you can forward the PostgreSQL pod port to your local machine:

```Bash
kubectl port-forward -n postgres statefulset/postgres 5432:5432
```

Then connect your local client (e.g., DBeaver) to:

- **Host:** `localhost`
- **Port:** `5432`
- **Database:** `mydb`
- **Username:** `myuser`
- **Password:** `mypassword`

> **Note:** The `kubectl port-forward` command must remain running for the connection to stay open. This is useful for quick local access without exposing a NodePort on your network.

### With pgAdmin

```Bash
# Apply PostgreSQL manifests first, then:
kubectl apply -f k8s/pgadmin-deployment.yaml
kubectl apply -f k8s/pgadmin-service.yaml

# Access pgAdmin
kubectl port-forward -n postgres deployment/pgadmin 8080:80
```

Open http://localhost:8080 and log in with `admin@example.com` / `admin_password`.

### Connecting pgAdmin to PostgreSQL

When adding a new server in pgAdmin, use:

- **Host:** `postgres-0.postgres` (StatefulSet pod DNS)
- **Port:** `5432`
- **Maintenance database:** `mydb`
- **Username:** `myuser`
- **Password:** `mypassword`

To connect from outside the cluster (e.g., DBeaver on your host machine), use:

- **Host:** `<node-ip>` (from `kubectl get nodes -o wide`)
- **Port:** `30032`
- **Database:** `mydb`
- **Username:** `myuser`
- **Password:** `mypassword`

### Cleanup

```Bash
kubectl delete namespace postgres
```

This removes all resources including the PVC and data. To keep volumes:

```Bash
kubectl delete -f k8s/postgres-statefulset.yaml
kubectl delete -f k8s/pgadmin-deployment.yaml
kubectl delete -f k8s/postgres-service.yaml
kubectl delete -f k8s/pgadmin-service.yaml
kubectl delete -f k8s/postgres-secret.yaml
# PVCs persist — delete manually if needed
kubectl delete -n postgres pvc --all
```
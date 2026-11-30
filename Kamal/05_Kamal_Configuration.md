# Phase 5 – Kamal Configuration & Deployment

## 1. Objective

Deploy the QuickLinks application to Docker containers inside Ubuntu (WSL2) using **Kamal**.

By the end of this phase:

- Kamal is installed and configured in Ubuntu.
- Docker Hub is used as the container image registry.
- Kamal connects to the deployment server through SSH.
- Redis runs as a managed accessory container.
- QuickLinks runs as a managed application container.
- Kamal Proxy routes incoming traffic to the application.
- The deployed API is accessible through the Kamal Proxy on port `8080`.

---

## 2. What is Kamal?

Kamal is a deployment tool that automates deploying containerized applications to servers.

It works with Docker rather than replacing Docker.

### Docker vs Kamal

| Docker | Kamal |
|---|---|
| Builds Docker images | Automates image deployment |
| Runs containers | Manages application containers |
| Creates Docker networks | Configures deployment networking |
| Runs Redis containers | Manages Redis as an accessory |
| Provides container isolation | Coordinates deployment and replacement |

**In simple terms:**

- Docker handles containerization.
- Kamal handles deployment and orchestration.

### What Kamal automates

1. Builds the application Docker image.
2. Pushes the image to a container registry.
3. Connects to the deployment server using SSH.
4. Pulls the image onto the server.
5. Starts the application container.
6. Starts and manages accessories such as Redis.
7. Configures Kamal Proxy to route traffic.
8. Handles subsequent deployments and container replacement.

---

## 3. Deployment Architecture

Our deployment environment:

- Windows 11 – Development machine.
- Ubuntu 24.04 (WSL2) – Deployment server.
- Docker Engine – Container runtime.
- Docker Hub – Image registry.
- Kamal – Deployment automation.

### Architecture

```text
             Windows Machine
          (Visual Studio Development)
                     |
                     | Source Code
                     v
              Ubuntu / WSL2
             (Kamal Deployment)
                     |
             +-------+-------+
             |               |
             v               v
        Docker Build     SSH Connection
             |               |
             v               v
        Docker Image    Deployment Server
             |
             v
        Docker Hub
             |
             | Pull Image
             v
        Docker Engine
             |
       +-----+------------------+
       |                        |
       v                        v
 QuickLinks App             Redis
 Container                  Container
       |                        |
       +-----------+------------+
                   |
                   v
              Kamal Proxy
               Port 8080
```

**Important:** Application development remains on Windows using Visual Studio. Ubuntu/WSL2 is our deployment environment.

---

## 4. Install Prerequisites

Kamal is written in Ruby and distributed as a Ruby gem.

Therefore, Ruby is required to install and execute Kamal.

### Install Ruby

```bash
sudo apt update
sudo apt install ruby-full build-essential -y
```

Verify:

```bash
ruby --version
gem --version
```

### Install Kamal

```bash
gem install kamal --user-install
```

Add the Ruby gem executable directory to PATH:

```bash
echo 'export PATH="$HOME/.local/share/gem/ruby/3.2.0/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify:

```bash
kamal version
```

Installed version: `2.12.0`

---

## 5. Initialize Kamal

Navigate to the QuickLinks project directory:

```bash
cd /mnt/d/QuickLinks-WebAPP/QuickLinks
```

Initialize Kamal:

```bash
kamal init
```

This generates the initial configuration and supporting files.

Important generated files:

```text
QuickLinks/
├── .kamal/
│   ├── hooks/
│   └── secrets
│
└── config/
    └── deploy.yml
```

### Purpose of these files

| File | Responsibility |
|---|---|
| `config/deploy.yml` | Main deployment configuration |
| `.kamal/secrets` | Stores deployment credentials |
| `.kamal/hooks/` | Optional deployment lifecycle hooks |

---

## 6. Configure Kamal – deploy.yml

The `config/deploy.yml` file defines how Kamal deploys our application.

Our final configuration:

```yaml
service: quicklinks

image: yashbandal/quicklinks

servers:
  web:
    - 127.0.0.1

proxy:
  ssl: false
  host: quicklinks.test
  app_port: 3000
  run:
    http_port: 8080

registry:
  server: docker.io
  username: yashbandal
  password:
    - KAMAL_REGISTRY_PASSWORD

builder:
  arch: amd64

env:
  clear:
    REDIS_CONNECTION: quicklinks-redis:6379

ssh:
  user: deltax
  port: 2222
  keys:
    - ~/.ssh/id_ed25519

accessories:
  redis:
    image: redis:7.4
    host: 127.0.0.1
    cmd: redis-server --appendonly yes
    directories:
      - data:/data
```

### Understanding the configuration

#### 6.1 Service

```yaml
service: quicklinks
```

Logical name identifying our application deployment.

Kamal uses this name to organize containers, proxy configuration, and deployment resources.

#### 6.2 Image

```yaml
image: yashbandal/quicklinks
```

Identifies the Docker image repository.

Our image is stored in Docker Hub under:

`yashbandal/quicklinks`

Kamal tags deployed images using the Git commit SHA.

#### 6.3 Servers

```yaml
servers:
  web:
    - 127.0.0.1
```

Defines where the application should be deployed.

`127.0.0.1` refers to the Ubuntu/WSL2 machine itself.

We are using WSL2 as our deployment server, so the deployment target is local to Ubuntu.

#### 6.4 Proxy

```yaml
proxy:
  ssl: false
  host: quicklinks.test
  app_port: 3000
  run:
    http_port: 8080
```

Configures Kamal Proxy.

| Setting | Purpose |
|---|---|
| `ssl: false` | Disables TLS termination at Kamal Proxy |
| `host` | Hostname used for routing |
| `app_port` | Internal application port |
| `http_port` | Published HTTP port of Kamal Proxy |

Our application listens on port `3000` inside its container.

Kamal Proxy exposes port `8080` on the WSL host.

Windows IIS will later reverse-proxy HTTPS traffic to this port.

#### 6.5 Registry

```yaml
registry:
  server: docker.io
  username: yashbandal
  password:
    - KAMAL_REGISTRY_PASSWORD
```

Defines the container image registry.

We use Docker Hub to store and retrieve application images.

The password is referenced through an environment variable instead of being hardcoded into the deployment configuration.

#### 6.6 Builder

```yaml
builder:
  arch: amd64
```

Specifies the target architecture for the Docker image build.

#### 6.7 Environment variables

```yaml
env:
  clear:
    REDIS_CONNECTION: quicklinks-redis:6379
```

Provides the Redis connection string to the application container.

`quicklinks-redis` is the Redis container's hostname on the shared Docker network.

This is a non-secret configuration value, so it is placed under `clear`.

#### 6.8 SSH

```yaml
ssh:
  user: deltax
  port: 2222
  keys:
    - ~/.ssh/id_ed25519
```

Defines how Kamal connects to the deployment server.

| Setting | Value |
|---|---|
| SSH user | `deltax` |
| SSH port | `2222` |
| Authentication | Ed25519 private key |
| Host | `127.0.0.1` |

SSH allows Kamal to execute deployment commands on the server.

#### 6.9 Accessories

```yaml
accessories:
  redis:
    image: redis:7.4
    host: 127.0.0.1
    cmd: redis-server --appendonly yes
    directories:
      - data:/data
```

Accessories are supporting services required by the application.

We use Redis as an accessory rather than manually managing its container.

| Setting | Purpose |
|---|---|
| `image` | Redis Docker image |
| `host` | Server where Redis runs |
| `cmd` | Starts Redis with append-only persistence |
| `directories` | Maps persistent host storage to `/data` |

Redis data is stored in:

```text
quicklinks-redis/data
```

The Docker volume mapping keeps Redis data outside the container's writable filesystem.

---

## 7. Configure Deployment Secrets

Credentials should not be stored directly in `config/deploy.yml`.

Kamal reads secrets from `.kamal/secrets`.

Open:

```bash
nano .kamal/secrets
```

Add:

```bash
KAMAL_REGISTRY_PASSWORD=YOUR_DOCKERHUB_ACCESS_TOKEN
```

We generated a Docker Hub Personal Access Token with **Read & Write** permissions.

### Why use an access token?

An access token provides registry authentication without storing the account password in the deployment configuration.

Important:

- Never commit `.kamal/secrets`.
- Never expose the token in logs or screenshots.
- Keep `.kamal/secrets` in `.gitignore`.

Verify that Git ignores the file:

```bash
git check-ignore -v .kamal/secrets
```

---

## 8. Configure Docker Hub Authentication

We initially attempted to use GitHub Container Registry (GHCR).

The image built successfully, but pushing failed with:

```text
permission_denied:
The token provided does not match expected scopes.
```

The issue was registry token authorization, not the Docker build.

We switched to Docker Hub.

### Final registry configuration

```yaml
image: yashbandal/quicklinks

registry:
  server: docker.io
  username: yashbandal
  password:
    - KAMAL_REGISTRY_PASSWORD
```

### Validate configuration

```bash
kamal config
```

The resolved configuration confirmed:

```text
:repository: docker.io/yashbandal/quicklinks

:absolute_image:
  docker.io/yashbandal/quicklinks:01ebed420131b0e52a43327e7360800940c082f0
```

The image tag corresponds to the Git commit used for deployment.

### Authenticate with the registry

```bash
kamal registry login
```

This successfully authenticated both:

1. The local Docker Engine, which builds and pushes the image.
2. The remote deployment host, which pulls the image.

---

## 9. Deploy the Application

After configuring Kamal and registry authentication, execute:

```bash
kamal setup
```

`kamal setup` performs the initial deployment and prepares the server.

### Deployment workflow

```text
kamal setup
     |
     v
Build Docker Image
     |
     v
Push Image to Docker Hub
     |
     v
SSH into Deployment Host
     |
     v
Pull Application Image
     |
     v
Create Kamal Docker Network
     |
     +----------------------+
     |                      |
     v                      v
Start Redis             Start Kamal Proxy
Accessory               Container
     |                      |
     +----------+-----------+
                |
                v
       Start QuickLinks App
             Container
                |
                v
       Configure Proxy Route
                |
                v
         Health Check
                |
                v
       Deployment Complete
```

### What happened during our deployment?

The deployment log confirmed:

| Operation | Result |
|---|---|
| Docker image build | Successful |
| Image push to Docker Hub | Successful |
| Remote registry login | Successful |
| Image pull | Successful |
| Kamal Docker network | Created |
| Kamal Proxy | Started |
| Redis accessory | Started |
| QuickLinks container | Started |
| Proxy route | Configured |
| Application health check | Passed |

The final deployment completed in approximately 53 seconds.

Important deployment log message:

```text
First web container is healthy on 127.0.0.1
```

This confirms that the first application container passed Kamal's health check.

---

## 10. Understanding the Running Containers

Kamal created and manages three important containers.

| Container | Responsibility |
|---|---|
| `kamal-proxy` | Receives HTTP traffic and forwards requests |
| `quicklinks-redis` | Stores URL mappings, counters, and ranking data |
| `quicklinks-web-<version>` | Runs the QuickLinks ASP.NET Core application |

All three containers participate in the `kamal` Docker network.

### Useful Docker commands

List running containers:

```bash
docker ps
```

Inspect application logs:

```bash
kamal app logs
```

Inspect Redis logs:

```bash
docker logs quicklinks-redis
```

Inspect Kamal Proxy logs:

```bash
docker logs kamal-proxy
```

Inspect Docker networks:

```bash
docker network ls
```

Inspect the Kamal network:

```bash
docker network inspect kamal
```

---

## 11. Verify the Deployment

Before configuring Windows IIS, we tested the application directly through Kamal Proxy.

Kamal Proxy listens on port `8080`.

### 11.1 Health endpoint

```bash
curl -i \
  -H "Host: quicklinks.test" \
  http://localhost:8080/up
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"ok"}
```

### 11.2 Create a short link

```bash
curl -i -X POST http://localhost:8080/links \
  -H "Host: quicklinks.test" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://deltax.com"}'
```

Actual response:

```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Location: /BLfaIi
```

Response body:

```json
{
  "code": "BLfaIi",
  "url": "https://deltax.com",
  "expiresAt": "2026-12-30T05:52:22.9047615+00:00"
}
```

### 11.3 Test redirect

```bash
curl -i \
  -H "Host: quicklinks.test" \
  http://localhost:8080/BLfaIi
```

Expected:

```http
HTTP/1.1 302 Found
Location: https://deltax.com
```

The redirect test passed.

---

## 12. Final Deployment Architecture

Our current working deployment:

```text
                 Windows 11
                     |
                     |
              Future IIS Setup
                     |
                     | HTTP :8080
                     v
              Ubuntu / WSL2
                     |
                     v
                Kamal Proxy
                  :8080
                     |
                     | Docker Network
                     |
             +-------+-------+
             |               |
             v               v
        QuickLinks App      Redis
          :3000           :6379
             |
             v
          ASP.NET Core
          Minimal API
```

### Important ports

| Port | Service | Environment |
|---|---|---|
| `2222` | SSH | Ubuntu/WSL2 |
| `3000` | QuickLinks application | Docker container |
| `6379` | Redis | Docker container |
| `8080` | Kamal Proxy HTTP | Ubuntu/WSL2 |
| `443` | Kamal Proxy HTTPS listener | Ubuntu/WSL2 |

Kamal Proxy has a published HTTPS listener on port `443`, but our configured proxy currently uses `ssl: false`. Windows IIS will handle HTTPS in the intended architecture.

---

## 13. Important Concepts Learned

1. **Kamal:** Deployment automation for containerized applications.
2. **Container Registry:** A remote repository used to store and distribute Docker images.
3. **Docker Hub:** Our selected image registry.
4. **SSH Deployment:** Kamal remotely executes Docker commands on the deployment server.
5. **Kamal Proxy:** Routes requests to the correct application container based on the hostname.
6. **Accessories:** Supporting containers such as Redis that Kamal manages alongside the application.
7. **Persistent Storage:** Keeps Redis data outside the container's writable filesystem.
8. **Image Tagging:** Git commit SHA identifies the deployed application version.
9. **Health Check:** Confirms the application is healthy after deployment.

---

## 14. Phase Completion Checklist

- [x] Install Ruby.
- [x] Install Kamal.
- [x] Initialize Kamal.
- [x] Configure `config/deploy.yml`.
- [x] Configure SSH deployment access.
- [x] Configure Docker Hub registry.
- [x] Store registry credentials in `.kamal/secrets`.
- [x] Validate Kamal configuration.
- [x] Authenticate with Docker Hub.
- [x] Build and push the application image.
- [x] Start Redis accessory.
- [x] Start QuickLinks application container.
- [x] Start Kamal Proxy.
- [x] Verify application health.
- [x] Verify short-link creation.
- [x] Verify redirect functionality.

**Phase 5: Completed successfully.**

---

## 15. Next Phase – Windows IIS Configuration

The next phase connects Windows IIS to the Kamal Proxy running inside WSL2.

Target architecture:

```text
Browser
   |
   | https://quicklinks.test
   v
Windows IIS
   |
   | Reverse Proxy
   v
localhost:8080
   |
   v
Kamal Proxy (WSL2)
   |
   v
QuickLinks Container
```

Planned tasks:

- Install and configure IIS.
- Install URL Rewrite.
- Install Application Request Routing (ARR).
- Enable reverse proxy.
- Configure the `quicklinks.test` hostname.
- Configure HTTPS and a local development certificate.
- Test the complete Windows-to-WSL request flow.

**Phase 6: IIS + Local Domain + HTTPS Configuration**

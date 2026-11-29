# Phase 4 – Dockerization of QuickLinks

## 1. Objective

Dockerize the QuickLinks ASP.NET Core Web API application and Redis database.

The goal is to run both services as independent Docker containers inside Ubuntu (WSL2), allowing the application and its dependencies to run consistently without installing .NET or Redis directly on Ubuntu.

### Technology Stack

| Component | Technology |
|---|---|
| Application | ASP.NET Core Minimal API |
| Framework | .NET 10 |
| Database / Cache | Redis 7.4 |
| Containerization | Docker |
| Host Environment | Ubuntu 24.04 (WSL2) |
| Application Port | 3000 |
| Redis Port | 6379 |

---

## 2. Understand the Architecture

We have two separate containers connected through a custom Docker network.

```text
Windows 11
│
├── Visual Studio 2026
│   └── QuickLinks source code
│
└── WSL2 – Ubuntu 24.04
    │
    └── Docker Engine
        │
        └── quicklinks-network
            │
            ├── QuickLinks Container
            │   ├── Image: quicklinks:1.0
            │   └── Port: 3000
            │
            └── Redis Container
                ├── Image: redis:7.4
                └── Port: 6379
```

### Container Communication

QuickLinks connects to Redis using:

```text
quicklinks-redis:6379
```

Why not `localhost:6379`?

Inside a container, `localhost` refers to that container itself.

Since Redis is running in another container, we use its container name as the hostname.

Docker's internal DNS resolves container names for containers connected to the same user-defined network.

---

## 3. Project Structure

The Dockerfile and `.dockerignore` are placed alongside the solution file.

```text
QuickLinks/
│
├── Dockerfile
├── .dockerignore
├── QuickLinks.slnx
├── APP_OVERVIEW.md
│
└── QuickLinks/
    ├── QuickLinks.csproj
    ├── Program.cs
    ├── Contracts/
    ├── Middleware/
    ├── Services/
    └── Properties/
```

Important: The Docker build context is the outer `QuickLinks` directory.

---

## 4. Create the Dockerfile

### Why a Dockerfile?

A Dockerfile contains instructions Docker follows to build an image.

We use a multi-stage build to separate application compilation from application execution.

### Multi-stage build

**Stage 1 – Build**

Uses the .NET SDK image to restore dependencies, compile and publish the application.

**Stage 2 – Runtime**

Uses the smaller ASP.NET Runtime image to execute the published application.

### Dockerfile

```dockerfile
# Stage 1: Build the application
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

WORKDIR /src

# Copy solution and project files
COPY QuickLinks.slnx .
COPY QuickLinks/QuickLinks.csproj QuickLinks/

# Restore dependencies
RUN dotnet restore

# Copy remaining source code
COPY QuickLinks/ QuickLinks/

# Publish application
RUN dotnet publish QuickLinks/QuickLinks.csproj \
    -c Release \
    -o /app/publish \
    --no-restore


# Stage 2: Run the application
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final

WORKDIR /app

COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:3000

EXPOSE 3000

ENTRYPOINT ["dotnet", "QuickLinks.dll"]
```

### Important Dockerfile instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Selects a base image |
| `AS build` | Names a build stage |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files into the image |
| `RUN` | Executes commands during image building |
| `dotnet restore` | Downloads NuGet dependencies |
| `dotnet publish` | Compiles and publishes the application |
| `ENV` | Sets an environment variable |
| `EXPOSE` | Documents the container port |
| `ENTRYPOINT` | Defines the default startup command |

**Important:** `EXPOSE 3000` does not publish the port to the host. Port publishing is configured when creating the container using `-p`.

---

## 5. Create .dockerignore

### Why .dockerignore?

Docker sends the build context to the Docker Engine.

We don't need to send locally generated build files, Git history or IDE-specific files.

Create `.dockerignore` alongside the Dockerfile.

```text
**/bin/
**/obj/
.git/
.vs/
.vscode/
*.user
*.suo
```

### What are we excluding?

| Pattern | Purpose |
|---|---|
| `**/bin/` | Excludes compiled binaries |
| `**/obj/` | Excludes intermediate build files |
| `.git/` | Excludes Git history |
| `.vs/` | Excludes Visual Studio configuration |
| `.vscode/` | Excludes VS Code configuration |
| `*.user` | Excludes user-specific project settings |
| `*.suo` | Excludes Visual Studio solution user options |

Docker will compile the application inside its own SDK build stage, so locally generated `bin` and `obj` directories are unnecessary.

---

## 6. Build the Docker Image

### Step 1 – Open Ubuntu

Our source code is stored on the Windows D: drive.

WSL can access it through `/mnt/d/`.

Navigate to the project directory:

```bash
cd /mnt/d/QuickLinks-WebAPP/QuickLinks
```

Verify the files:

```bash
ls -la
```

Expected files:

```text
Dockerfile
.dockerignore
QuickLinks.slnx
QuickLinks/
APP_OVERVIEW.md
```

### Step 2 – Build the image

```bash
docker build -t quicklinks:1.0 .
```

### Understand the command

| Part | Meaning |
|---|---|
| `docker build` | Builds a Docker image |
| `-t` | Assigns a name and tag |
| `quicklinks` | Image name |
| `1.0` | Image tag |
| `.` | Current directory as build context |

### What happens during the build?

1. Docker downloads the .NET 10 SDK image.
2. Copies the solution and project files.
3. Restores NuGet dependencies.
4. Copies the remaining source code.
5. Publishes the application.
6. Downloads the ASP.NET Runtime image.
7. Copies published files into the final image.
8. Creates the final image.

Expected result:

```text
[+] Building ... FINISHED
naming to docker.io/library/quicklinks:1.0
```

Our build completed successfully.

### Verify the image

```bash
docker images
```

We should see:

```text
REPOSITORY    TAG    IMAGE ID    CREATED    SIZE
quicklinks    1.0    ...
```

### Image naming and tagging

The image name and tag are user-defined.

Examples:

```text
quicklinks:1.0
quicklinks:1.1
quicklinks:2.0
quicklinks:latest
quicklinks:dev
```

A new tag can identify another build:

```bash
docker build -t quicklinks:1.1 .
```

Docker does not automatically determine which tag is newer. Tags are labels assigned by the developer.

---

## 7. Create a Docker Network

### Why do we need a network?

Our application and Redis are separate containers.

They need a way to communicate with each other.

Create a custom Docker network:

```bash
docker network create quicklinks-network
```

Expected output:

```text
65e3488a292c...
```

Verify:

```bash
docker network ls
```

Expected:

```text
NETWORK ID     NAME                 DRIVER
...            bridge               bridge
...            host                 host
...            none                 null
...            quicklinks-network   bridge
```

### What is a bridge network?

A bridge network provides isolated networking between containers on the same Docker host.

Containers connected to the same user-defined bridge network can communicate using their container names.

---

## 8. Run Redis as a Docker Container

We don't install Redis directly on Ubuntu.

Instead, we use the official Redis Docker image.

### Step 1 – Run Redis

```bash
docker run -d \
  --name quicklinks-redis \
  --network quicklinks-network \
  -p 6379:6379 \
  redis:7.4
```

### Understand the command

| Option | Meaning |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | Runs in detached mode |
| `--name` | Assigns a container name |
| `--network` | Connects the container to a network |
| `-p` | Publishes a container port |
| `redis:7.4` | Redis image and tag |

### Port mapping

```text
-p HOST_PORT:CONTAINER_PORT
```

For Redis:

```text
-p 6379:6379
```

The Ubuntu host can now access Redis through port 6379.

Other containers on the Docker network can access it through:

```text
quicklinks-redis:6379
```

### Step 2 – Verify the container

```bash
docker ps
```

Expected:

```text
CONTAINER ID   IMAGE       STATUS          PORTS
...            redis:7.4   Up ...          0.0.0.0:6379->6379/tcp
```

### Step 3 – Test Redis

```bash
docker exec -it quicklinks-redis redis-cli PING
```

Expected response:

```text
PONG
```

Redis is now running and responding.

---

## 9. Run the QuickLinks Application Container

Now that Redis is running, we can start QuickLinks.

### Step 1 – Start the application

```bash
docker run -d \
  --name quicklinks-app \
  --network quicklinks-network \
  -p 3000:3000 \
  -e REDIS_CONNECTION=quicklinks-redis:6379 \
  quicklinks:1.0
```

### Understand the command

| Option | Meaning |
|---|---|
| `-d` | Run in background |
| `--name` | Container name |
| `--network` | Connect to the custom network |
| `-p 3000:3000` | Publish application port |
| `-e` | Pass an environment variable |
| `REDIS_CONNECTION` | Redis connection configuration |
| `quicklinks:1.0` | Application image |

### Important: Environment variable

Our application expects:

```text
REDIS_CONNECTION
```

We provide:

```text
REDIS_CONNECTION=quicklinks-redis:6379
```

This allows QuickLinks to find Redis through Docker's internal DNS.

### Step 2 – Verify both containers

```bash
docker ps
```

Expected:

```text
CONTAINER ID   IMAGE            STATUS       PORTS
...            quicklinks:1.0   Up ...       0.0.0.0:3000->3000/tcp
...            redis:7.4        Up ...       0.0.0.0:6379->6379/tcp
```

### Step 3 – Inspect application logs

```bash
docker logs quicklinks-app
```

Expected startup messages:

```text
Now listening on: http://[::]:3000
Application started.
Hosting environment: Production
```

### Step 4 – Test the health endpoint

```bash
curl http://localhost:3000/up
```

Expected:

```json
{"status":"ok"}
```

The `/up` endpoint checks Redis connectivity.

A successful response confirms that QuickLinks can communicate with Redis.

---

## 10. API End-to-End Testing

Now we test the actual application functionality.

### Test 1 – Create a short link

```bash
curl -X POST http://localhost:3000/links \
  -H "Content-Type: application/json" \
  -d '{"url":"https://oxy7aqua.com/"}'
```

Expected response:

```json
{
  "code": "aoWva3",
  "url": "https://oxy7aqua.com/",
  "expiresAt": "2026-12-29T18:13:26.6297142+00:00"
}
```

The application generates a short code and stores the original URL in Redis.

The link is stored with a TTL (Time To Live).

### Test 2 – Redirect

```bash
curl -i http://localhost:3000/aoWva3
```

Expected:

```http
HTTP/1.1 302 Found
Location: https://oxy7aqua.com/
```

The `302 Found` response instructs the client to redirect to the original URL.

The application also updates the visit counter and popular-link ranking.

### Test 3 – Check visit statistics

```bash
curl http://localhost:3000/links/aoWva3/stats
```

Expected:

```json
{
  "code": "aoWva3",
  "visits": 1
}
```

The visit count increases every time the short link is accessed successfully.

### Test 4 – Check popular links

```bash
curl http://localhost:3000/top
```

Our actual result after four redirect requests:

```json
[
  {
    "code": "aoWva3",
    "url": "https://oxy7aqua.com/",
    "visits": 4
  }
]
```

This confirms that the Redis Sorted Set ranking is working correctly.

---

## 11. Important Docker Commands Reference

### Images

```bash
# List images
docker images

# Build an image
docker build -t quicklinks:1.0 .

# Remove an image
docker rmi quicklinks:1.0
```

### Containers

```bash
# List running containers
docker ps

# List all containers, including stopped ones
docker ps -a

# View application logs
docker logs quicklinks-app

# Follow logs continuously
docker logs -f quicklinks-app

# Execute a command inside a container
docker exec -it quicklinks-redis redis-cli PING

# Stop a container
docker stop quicklinks-app

# Start an existing stopped container
docker start quicklinks-app

# Remove a stopped container
docker rm quicklinks-app
```

### Networks

```bash
# List networks
docker network ls

# Create a network
docker network create quicklinks-network

# Inspect a network
docker network inspect quicklinks-network
```

### Redis

```bash
# Test Redis
docker exec -it quicklinks-redis redis-cli PING

# Open Redis CLI
docker exec -it quicklinks-redis redis-cli

# List Redis keys
docker exec -it quicklinks-redis redis-cli KEYS "quicklinks:*"
```

Note: `KEYS` is useful for this small practice environment. Avoid using it on large production datasets because it can block Redis while scanning keys.

---

## 12. Troubleshooting

### Problem 1 – Container name already in use

Error:

```text
The container name "/quicklinks-app" is already in use.
```

Reason:

Docker retains stopped containers. Their names remain reserved.

Solution:

```bash
docker ps -a
docker rm quicklinks-app
```

Then recreate the container.

### Problem 2 – Redis connection failure

Check Redis:

```bash
docker ps
docker logs quicklinks-redis
```

Check network membership:

```bash
docker network inspect quicklinks-network
```

Verify that both containers are connected to the same network.

Check the application environment variable:

```bash
docker inspect quicklinks-app
```

### Problem 3 – Application is not responding

Check logs:

```bash
docker logs quicklinks-app
```

Check whether the container is running:

```bash
docker ps -a
```

### Problem 4 – Port already allocated

If port 3000 or 6379 is already occupied, Docker cannot publish the requested port.

Check running containers:

```bash
docker ps
```

Also check host processes if necessary.

---

## 13. Phase 4 – Final Checklist

- [x] Understood Dockerfile and multi-stage builds.
- [x] Created Dockerfile.
- [x] Created `.dockerignore`.
- [x] Built `quicklinks:1.0`.
- [x] Created `quicklinks-network`.
- [x] Pulled Redis 7.4 image.
- [x] Started `quicklinks-redis`.
- [x] Verified Redis using PING.
- [x] Started `quicklinks-app`.
- [x] Connected QuickLinks to Redis.
- [x] Verified `/up`.
- [x] Tested POST `/links`.
- [x] Tested GET `/{code}`.
- [x] Tested GET `/links/{code}/stats`.
- [x] Tested GET `/top`.
- [x] Verified visit count of 4.

**Phase 4 completed successfully.**

---

## 14. What Comes Next?

### Phase 5 – Kamal Deployment

In the next phase, we'll introduce Kamal.

Kamal will help us deploy and manage our Dockerized application on our WSL2 Ubuntu environment.

Planned topics:

1. What Kamal is and why we need it.
2. Install Ruby and Kamal.
3. Understand `config/deploy.yml`.
4. Configure the Docker registry.
5. Configure SSH access.
6. Configure the application and Redis accessory.
7. Deploy QuickLinks.
8. Configure Kamal Proxy.

Our intended deployment flow:

```text
Windows Browser / Postman
          |
          v
IIS – Windows
quicklinks.test:443
          |
          v
localhost:8080
          |
          v
Kamal Proxy – WSL2
          |
          v
QuickLinks Container
Port 3000
          |
          v
Redis Container
Port 6379
```

**End of Phase 4 – Dockerization**

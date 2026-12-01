
## Our Entire Architecture
<img width="500" alt="image" src="https://github.com/user-attachments/assets/8c4793e9-8c2c-4ea6-bb21-64b50a8dc42c" />


# QuickLinks – Final Run & Deployment Guide

## 1. Two ways to run the application

We have two independent environments.

| Component | Local Development | Container Deployment |
|---|---|---|
| Application | Visual Studio / VS Code | Docker + Kamal |
| Application URL | `http://localhost:5000` | `https://quicklinks.test` |
| Application runtime | Windows process | WSL2 Docker container |
| Redis | Local Redis container | Kamal Redis accessory |
| Redis connection | `127.0.0.1:6379` | `quicklinks-redis:6379` |
| Debugging | Visual Studio debugger | Docker/Kamal logs |
| Deployment | Not required | `kamal deploy` |

**Important:** Both environments use separate Redis instances. Local development does not modify deployed application data.

---

# 2. Local Development – Visual Studio / VS Code

Use this environment when developing, debugging, and testing code changes.

### Step 1 – Start WSL2 and Docker

Open Ubuntu (WSL2).

```bash
# Start Docker Engine
sudo systemctl start docker

# Verify Docker
docker ps
```

Docker Engine runs inside WSL2.

### Step 2 – Start Local Redis

We created a separate Redis container named `quicklinks-redis-local`.

Start it:

```bash
docker start quicklinks-redis-local
```

Verify:

```bash
docker ps
```

Test Redis:

```bash
docker exec quicklinks-redis-local redis-cli PING
```

Expected:

```text
PONG
```

The Redis container exposes:

```text
127.0.0.1:6379
```

Windows can connect to it through `127.0.0.1:6379`.

### Step 3 – Run the Application

Open the project:

```text
D:\QuickLinks-WebAPP\QuickLinks
```

**Option A – Visual Studio**

1. Open `QuickLinks.slnx`.
2. Select the `http` launch profile.
3. Press F5.

**Option B – VS Code / Terminal**

Open PowerShell:

```powershell
cd D:\QuickLinks-WebAPP\QuickLinks\QuickLinks

dotnet run --launch-profile http
```

The application runs at:

```text
http://localhost:5000
```

The HTTP launch profile in `launchSettings.json` must contain:

```json
{
  "commandName": "Project",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development",
    "REDIS_CONNECTION": "127.0.0.1:6379"
  },
  "dotnetRunMessages": true,
  "applicationUrl": "http://localhost:5000"
}
```

### Step 4 – Open Redis Insight

Connect Redis Insight to:

| Setting | Value |
|---|---|
| Host | `127.0.0.1` |
| Port | `6379` |
| Username | Empty |
| Password | Empty |
| Database | `0` |

You can now inspect local QuickLinks Redis keys and values.

---

# 3. Container Environment – Docker + Kamal

This is our deployed environment.

The application and deployment Redis run inside Docker containers in WSL2.

### Step 1 – Start Docker

Open Ubuntu:

```bash
sudo systemctl start docker
```

Check containers:

```bash
docker ps -a
```

### Step 2 – Start Deployment Redis

Our deployment Redis accessory is named:

```text
quicklinks-redis
```

If the existing container is stopped:

```bash
docker start quicklinks-redis
```

Verify:

```bash
docker exec quicklinks-redis redis-cli PING
```

Expected:

```text
PONG
```

Its connection string inside the Kamal Docker network is:

```text
quicklinks-redis:6379
```

Redis persistence is configured through:

```yaml
accessories:
  redis:
    image: redis:7.4
    host: 127.0.0.1
    cmd: redis-server --appendonly yes
    directories:
      - data:/data
```

The Docker volume keeps Redis data separate from the container lifecycle.

### Step 3 – Start the Application

Navigate to the project directory in Ubuntu:

```bash
cd /mnt/d/QuickLinks-WebAPP/QuickLinks
```

Start the application using Kamal:

```bash
kamal app boot
```

If you need to reconcile or restore the entire deployment, including its proxy and accessories, use:

```bash
kamal deploy
```

Check running containers:

```bash
docker ps
```

Expected deployment components:

- `kamal-proxy`
- `quicklinks-redis`
- QuickLinks web application container

The application listens internally on port `3000`.

Kamal Proxy exposes HTTP on port `8080` and HTTPS on port `8443`. Windows IIS receives HTTPS traffic on port `443` and forwards it to port `8080`.

### Step 4 – Verify Application Logs

```bash
kamal app logs
```

Check Redis:

```bash
docker logs quicklinks-redis
```

Check Kamal Proxy:

```bash
docker logs kamal-proxy
```

---

# 4. Updating Code and Deploying Changes

This is the standard workflow whenever we modify the application.

For example:
- Add a new API endpoint.
- Modify `Program.cs`.
- Update `LinkService.cs`.
- Change middleware.
- Modify Redis operations.

### Step 1 – Develop and test locally

Start local Redis:

```bash
docker start quicklinks-redis-local
```

Run the application:

```powershell
dotnet run --launch-profile http
```

Test locally using:

```text
http://localhost:5000
```

Debug and verify your changes before deployment.

### Step 2 – Stop local application

Stop debugging in Visual Studio or press:

```text
Ctrl + C
```

if running through the terminal.

### Step 3 – Commit changes

Open Ubuntu:

```bash
cd /mnt/d/QuickLinks-WebAPP/QuickLinks
```

Check changes:

```bash
git status
```

Stage and commit:

```bash
git add .
git commit -m "Describe your changes"
```

**Important:** Our Kamal build uses the Git commit as its source. Commit the changes before deploying.

### Step 4 – Deploy using Kamal

```bash
kamal deploy
```

Kamal performs the deployment workflow:

1. Builds the updated Docker image.
2. Tags the image.
3. Pushes it to Docker Hub.
4. Connects to the WSL2 deployment host through SSH.
5. Updates the application container.
6. Configures the proxy to route traffic to the new application.
7. Performs application health checks.

Our existing IIS configuration, local hostname, and HTTPS certificate do not need to be recreated for normal application code updates.

### Step 5 – Verify deployment

```bash
kamal app logs
```

Open:

```text
https://quicklinks.test/up
```

The updated application should now be running.

### Useful Kamal Commands

| Purpose | Command |
|---|---|
| Initial setup (once) | `kamal setup` |
| Deploy updated code | `kamal deploy` |
| Start application | `kamal app boot` |
| Stop application | `kamal app stop` |
| Application logs | `kamal app logs` |
| Application details | `kamal app details` |
| View configuration | `kamal config` |
| Stop deployment | `kamal stop` |

For ordinary updates, use `kamal deploy`, not `kamal setup`.

---

# 5. API Testing – Postman

We will verify the following four APIs in both environments.

## Base URLs

| Environment | Base URL |
|---|---|
| Local | `http://localhost:5000` |
| Deployed | `https://quicklinks.test` |

Use the appropriate base URL when switching environments.

## Test 1 – Health Check

**Purpose:** Verify that the application can communicate with Redis.

Request:

```http
GET /up
```

Full local URL:

```text
http://localhost:5000/up
```

Full deployed URL:

```text
https://quicklinks.test/up
```

Expected response:

Status: `200 OK`

```json
{
  "status": "ok"
}
```

## Test 2 – Create Short Link

**Purpose:** Create a short URL and store its original URL in Redis.

Request:

```http
POST /links
```

Headers:

```http
Content-Type: application/json
```

Body – raw JSON:

```json
{
  "url": "https://www.google.com"
}
```

Expected response:

Status: `201 Created`

```json
{
  "code": "Ab12Cd",
  "url": "https://www.google.com",
  "expiresAt": "..."
}
```

The generated code will differ.

Save the returned `code`. We will use it in the next two tests.

## Test 3 – Check Link Statistics

**Purpose:** Retrieve the visit count for a short link.

Request:

```http
GET /links/{code}/stats
```

Example:

```text
GET /links/Ab12Cd/stats
```

Expected response:

Status: `200 OK`

```json
{
  "code": "Ab12Cd",
  "visits": 0
}
```

The initial count will normally be zero if this link has not been redirected yet.

## Test 4 – Redirect

**Purpose:** Retrieve the original URL and redirect the client.

Request:

```http
GET /{code}
```

Example:

```text
GET /Ab12Cd
```

Expected response:

Status: `302 Found`

```http
Location: https://www.google.com
```

**Important Postman setting:**

Disable automatic redirect following temporarily.

Otherwise, Postman will follow the redirect and display Google's response rather than the original `302 Found`.

After the redirect, run Test 3 again. The visit count should now be:

```json
{
  "code": "Ab12Cd",
  "visits": 1
}
```

This verifies that the redirect also increments the visit counter.

---

# 6. Quick Daily Reference

### Start Local Development

**Ubuntu:**

```bash
sudo systemctl start docker
docker start quicklinks-redis-local
docker exec quicklinks-redis-local redis-cli PING
```

**Visual Studio:** Select `http` and press F5.

Or use VS Code:

```powershell
dotnet run --launch-profile http
```

Local URL:

```text
http://localhost:5000
```

### Start / Restore Deployment

**Ubuntu:**

```bash
sudo systemctl start docker

cd /mnt/d/QuickLinks-WebAPP/QuickLinks

kamal deploy
```

Deployed URL:

```text
https://quicklinks.test
```

### Deploy After Code Changes

```bash
cd /mnt/d/QuickLinks-WebAPP/QuickLinks

git add .
git commit -m "Your update description"

kamal deploy
```

### Inspect Running Containers

```bash
docker ps
```

### Inspect Logs

```bash
kamal app logs
docker logs quicklinks-redis
docker logs kamal-proxy
```

---

# 7. Final Architecture Summary

```text
                    LOCAL DEVELOPMENT
                    -----------------

Visual Studio / VS Code
          |
          v
ASP.NET Core (Windows)
localhost:5000
          |
          v
Local Redis Container
127.0.0.1:6379


                    DEPLOYMENT
                    ----------

Browser / Postman
          |
          v
https://quicklinks.test
          |
          v
Windows IIS (:443)
          |
          v
ARR Reverse Proxy
          |
          v
Kamal Proxy (WSL2 :8080)
          |
          v
QuickLinks Docker Container (:3000)
          |
          v
Deployment Redis Container (:6379)
```

**Final operating principle:**

- Develop and debug locally using Visual Studio or VS Code.
- Use the local Redis container for development.
- Use Docker and Kamal for deployment.
- Use `kamal deploy` whenever committed code changes need to go live.
- Use Postman to verify the four core APIs in both environments.
- Use Redis Insight to inspect local Redis data.

**The local and deployed environments are independent. Keep their Redis connections separate.**

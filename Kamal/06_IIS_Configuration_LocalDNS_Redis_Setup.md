# Phase 6 – IIS Configuration, Local DNS & Redis Setup

## 1. Objective

Configure Windows IIS to act as a reverse proxy between the Windows host and the QuickLinks application deployed inside Docker on WSL2 using Kamal.

We will also configure a local development hostname (`quicklinks.test`), HTTPS using a self-signed SSL certificate, and Redis for both deployment and local development.

### Final Architecture

```text
Windows Browser / Postman
          |
          | https://quicklinks.test
          v
    Windows IIS (:443)
          |
          | ARR + URL Rewrite
          | HTTP reverse proxy
          v
    localhost:8080
          |
          v
    Kamal Proxy (WSL2)
          |
          v
    QuickLinks App Container
          |
          | Internal Docker Network
          v
       Redis Container
```

### Port Mapping

| Component | Port | Environment |
|---|---:|---|
| IIS HTTPS | 443 | Windows |
| IIS HTTP | 80 | Windows |
| Kamal Proxy HTTP | 8080 | WSL2 |
| Kamal Proxy HTTPS | 8443 | WSL2 |
| QuickLinks application | 3000 | Docker internal |
| Deployment Redis | 6379 | Docker internal |
| Local Redis | 6379 | WSL2 loopback published to Windows |

---

# Part A – Windows IIS Configuration

## 2. Install IIS

IIS (Internet Information Services) is Microsoft's web server for Windows.

We use IIS as the entry point for incoming requests. It receives HTTPS traffic and forwards requests to Kamal Proxy running inside WSL2.

### Enable IIS

1. Open Windows Features.
2. Enable **Internet Information Services**.
3. Enable the following features:
   - Web Management Tools
   - IIS Management Console
   - World Wide Web Services
   - Application Development Features

Open IIS Manager:

```powershell
inetmgr
```

Verify that the IIS Manager opens successfully.

## 3. Install IIS Extensions

We need two additional IIS extensions.

### 3.1 URL Rewrite

URL Rewrite allows IIS to rewrite incoming request URLs and forward them to another server.

Download:

https://www.iis.net/downloads/microsoft/url-rewrite

### 3.2 Application Request Routing (ARR)

ARR enables IIS to function as a reverse proxy.

Download:

https://www.iis.net/downloads/microsoft/application-request-routing

After installation, restart IIS Manager.

### 3.3 Enable ARR Proxy

1. Open IIS Manager.
2. Select the server node (the machine name).
3. Open **Application Request Routing Cache**.
4. Select **Server Proxy Settings**.
5. Enable **Enable proxy**.
6. Click Apply.

Alternatively, use elevated PowerShell:

```powershell
& "$env:windir\System32\inetsrv\appcmd.exe" set config `
  -section:system.webServer/proxy `
  /enabled:"True" `
  /commit:apphost
```

We also enable host-header preservation:

```powershell
& "$env:windir\System32\inetsrv\appcmd.exe" set config `
  -section:system.webServer/proxy `
  /preserveHostHeader:"True" `
  /commit:apphost
```

This ensures IIS forwards the original hostname (`quicklinks.test`) to Kamal Proxy.

---

# Part B – Local DNS / Hostname Configuration

## 4. Configure quicklinks.test

We do not own a public domain for this project.

Instead, `quicklinks.test` is a local development hostname that resolves to our own Windows machine.

We configure this through the Windows hosts file.

### 4.1 Edit the hosts file

Open Notepad as Administrator.

Open:

```text
C:\Windows\System32\drivers\etc\hosts
```

Add:

```text
127.0.0.1 quicklinks.test
```

Save the file.

### 4.2 Verify hostname resolution

Run in PowerShell:

```powershell
ping quicklinks.test
```

Expected resolution:

```text
Pinging quicklinks.test [127.0.0.1]
```

The hostname now resolves to the local Windows machine.

**Important:** This is local hostname resolution, not public DNS. Other computers cannot automatically access this hostname.

---

# Part C – Configure IIS Website

## 5. Create IIS Website

Create a directory:

```text
C:\inetpub\QuickLinks
```

Open IIS Manager.

1. Right-click **Sites**.
2. Select **Add Website**.
3. Configure:

| Setting | Value |
|---|---|
| Site name | QuickLinks |
| Physical path | C:\inetpub\QuickLinks |
| Binding type | http |
| IP address | All Unassigned |
| Port | 80 |
| Host name | quicklinks.test |

Click OK.

The physical directory is simply the IIS website root. IIS will forward requests instead of hosting the ASP.NET application directly.

## 6. Configure HTTPS Binding

We want users to access:

```text
https://quicklinks.test
```

For local development, we generate a self-signed SSL certificate.

### 6.1 Generate certificate

Open PowerShell as Administrator:

```powershell
$cert = New-SelfSignedCertificate `
  -DnsName "quicklinks.test" `
  -CertStoreLocation "Cert:\LocalMachine\My" `
  -FriendlyName "QuickLinks Local HTTPS"
```

The certificate is created in:

```text
Cert:\LocalMachine\My
```

### 6.2 Export certificate

```powershell
Export-Certificate `
  -Cert $cert `
  -FilePath "C:\inetpub\QuickLinks\quicklinks-test.cer"
```

### 6.3 Trust the certificate

Import it into the Windows Trusted Root Certification Authorities store:

```powershell
Import-Certificate `
  -FilePath "C:\inetpub\QuickLinks\quicklinks-test.cer" `
  -CertStoreLocation "Cert:\LocalMachine\Root"
```

This makes Windows trust the locally generated certificate.

### 6.4 Configure IIS HTTPS binding

In IIS Manager:

1. Select QuickLinks website.
2. Open Bindings.
3. Add a new binding.

| Setting | Value |
|---|---|
| Type | https |
| IP address | All Unassigned |
| Port | 443 |
| Host name | quicklinks.test |
| Require SNI | Enabled |
| SSL certificate | QuickLinks Local HTTPS |

Save the binding.

**Note:** This is a locally trusted self-signed certificate, not a publicly issued certificate.

---

# Part D – Configure IIS Reverse Proxy

## 7. Create URL Rewrite Rule

We want IIS to forward incoming requests to Kamal Proxy inside WSL2.

Our Kamal Proxy HTTP port is:

```text
localhost:8080
```

### 7.1 Configure rewrite rule

1. Open IIS Manager.
2. Select the QuickLinks website.
3. Open URL Rewrite.
4. Select Add Rule(s).
5. Select Reverse Proxy.
6. Enter:

```text
localhost:8080
```

7. Apply the rule.

The generated rule should be equivalent to:

```xml
<rule name="ReverseProxyInboundRule1" stopProcessing="true">
    <match url="(.*)" />

    <conditions></conditions>

    <serverVariables></serverVariables>

    <action
        type="Rewrite"
        url="http://localhost:8080/{R:1}" />
</rule>
```

### 7.2 Important rewrite configuration

Ensure:

- Action type is **Rewrite**, not Redirect.
- Append query string is enabled.
- Stop processing of subsequent rules is enabled.
- Preserve Host Header is enabled in ARR.

The original hostname must reach Kamal Proxy so that it can identify the correct application.

### 7.3 Disable response-header hostname rewriting

We encountered an issue where IIS changed the application's redirect response:

```http
Location: https://deltax.com
```

into:

```http
Location: https://quicklinks.test
```

This was caused by ARR rewriting the host in response headers.

We fixed it by explicitly disabling reverse response-header rewriting:

```powershell
& "$env:windir\System32\inetsrv\appcmd.exe" set config `
  -section:system.webServer/proxy `
  /reverseRewriteHostInResponseHeaders:"False" `
  /commit:apphost
```

Restart IIS:

```powershell
iisreset
```

This preserves the original redirect destination returned by QuickLinks.

## 8. Important Port Conflict: IIS vs Kamal Proxy

Initially, Kamal Proxy was publishing HTTPS on port 443.

However, IIS also needs Windows port 443.

Under WSL2 mirrored networking, this caused a port conflict.

We resolved it by changing Kamal Proxy's external HTTPS port to 8443.

In `config/deploy.yml`:

```yaml
proxy:
  ssl: false
  host: quicklinks.test
  app_port: 3000
  run:
    http_port: 8080
    https_port: 8443
```

Apply the configuration:

```bash
kamal deploy
```

Then reboot Kamal Proxy to apply the updated published ports:

```bash
kamal proxy reboot
```

Expected port mappings:

```text
8080 -> Kamal Proxy HTTP
8443 -> Kamal Proxy HTTPS
```

Windows IIS now owns port 443.

---

# Part E – Redis Configuration

## 9. Redis Architecture

We use Redis for storing short URLs, tracking visits, and maintaining popular-link rankings.

We have two independent Redis instances:

1. Deployment Redis – used by the QuickLinks application deployed through Kamal.
2. Local Redis – used when running the application directly from Visual Studio or VS Code.

```text
                 Redis
                   |
          +--------+--------+
          |                 |
          v                 v
    Deployment Redis    Local Redis
          |                 |
      Kamal App        Visual Studio
          |                 |
      Docker Network    Windows localhost
```

This separation prevents local testing from modifying deployed application data.

## 10. Deployment Redis Accessory

We configured Redis as a Kamal accessory in `config/deploy.yml`.

```yaml
env:
  clear:
    REDIS_CONNECTION: quicklinks-redis:6379

accessories:
  redis:
    image: redis:7.4
    host: 127.0.0.1
    cmd: redis-server --appendonly yes
    directories:
      - data:/data
```

### Explanation

| Configuration | Purpose |
|---|---|
| `image: redis:7.4` | Redis Docker image |
| `host: 127.0.0.1` | Run the accessory on the WSL2 server |
| `cmd` | Start Redis with append-only persistence |
| `data:/data` | Persist Redis data in a Docker volume |
| `REDIS_CONNECTION` | Application's Redis connection string |

### Why use a Docker volume?

Without persistent storage, Redis data could be lost when the container is recreated.

We mount:

```text
data:/data
```

Redis stores its append-only file in `/data`.

The volume preserves Redis data independently of the container lifecycle.

### Verify deployment Redis

In Ubuntu:

```bash
docker ps
```

Check Redis logs:

```bash
docker logs quicklinks-redis
```

Test Redis:

```bash
docker exec quicklinks-redis redis-cli PING
```

Expected:

```text
PONG
```

---

## 11. Local Redis for Visual Studio / VS Code

We also need Redis when running the ASP.NET Core application directly on Windows.

Instead of connecting to deployment Redis, we run a separate Redis container.

### 11.1 Start local Redis container

In Ubuntu (WSL2):

```bash
docker run -d \
  --name quicklinks-redis-local \
  -p 127.0.0.1:6379:6379 \
  redis:7.4
```

### Explanation

- `-d`: Run in detached mode.
- `--name`: Give the container a recognizable name.
- `-p`: Publish the Redis port.
- `127.0.0.1`: Bind only to the loopback interface.
- `6379:6379`: Map host port 6379 to Redis container port 6379.

### 11.2 Verify local Redis

```bash
docker ps
```

Test:

```bash
docker exec quicklinks-redis-local redis-cli PING
```

Expected:

```text
PONG
```

### 11.3 Configure Visual Studio

Open:

```text
QuickLinks/Properties/launchSettings.json
```

Configure the HTTP profile:

```json
"http": {
  "commandName": "Project",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development",
    "REDIS_CONNECTION": "127.0.0.1:6379"
  },
  "dotnetRunMessages": true,
  "applicationUrl": "http://localhost:5000"
}
```

The HTTPS and IIS Express profiles can also use the same local Redis connection if needed.

**Important:** We use `127.0.0.1` instead of `localhost` to avoid IPv6/IPv4 resolution ambiguity. Our earlier Windows connectivity test showed that IPv6 localhost failed while IPv4 succeeded.

### 11.4 Application Redis initialization

In `Program.cs`:

```csharp
var redisConnectionString = builder.Configuration["REDIS_CONNECTION"]
    ?? throw new InvalidOperationException(
        "The REDIS_CONNECTION environment variable is required."
    );

builder.Services.AddSingleton<IConnectionMultiplexer>(_ =>
    ConnectionMultiplexer.Connect(redisConnectionString));
```

The application reads the connection string from configuration.

- Visual Studio: `127.0.0.1:6379`
- Kamal deployment: `quicklinks-redis:6379`

This allows the same application code to work in both environments.

---

# Part F – Redis Insight

## 12. Connect Redis Insight

Redis Insight provides a graphical interface to inspect Redis databases, keys, values, and expiry information.

We installed Redis Insight and connected it to our local Redis instance.

### Connection configuration

| Setting | Value |
|---|---|
| Database name | QuickLinks Local |
| Host | 127.0.0.1 |
| Port | 6379 |
| Username | Empty |
| Password | Empty |
| Database index | 0 |

Click **Add Redis Database**.

### 12.1 Inspect QuickLinks data

After creating a short link through the local application, open Redis Insight and browse the keys.

Our Redis key structure uses the `quicklinks:` prefix.

| Redis Key | Data Type | Purpose |
|---|---|---|
| `quicklinks:link:{code}` | String | Stores original URL |
| `quicklinks:visits:{code}` | String | Stores visit count |
| `quicklinks:top-links` | Sorted Set | Maintains link rankings |
| `quicklinks:rate:{clientIp}` | String | Tracks rate-limit requests |

Redis Insight helps us inspect:

- Stored short URLs.
- Visit counters.
- Sorted-set rankings.
- Key expiration (TTL).
- Rate-limit counters.

**Note:** Redis Insight is currently connected to local Redis. Deployment Redis is a separate instance.

---

# Part G – Verification

## 13. Verify IIS and HTTPS

Run these commands in Windows PowerShell:

### Health endpoint

```powershell
curl.exe -i https://quicklinks.test/up
```

Expected:

```http
HTTP/1.1 200 OK
```

```json
{
  "status": "ok"
}
```

### Test HTTP

```powershell
curl.exe -i http://quicklinks.test/up
```

Expected: HTTP 200.

## 14. Verify API Through IIS

### Create short link

```http
POST https://quicklinks.test/links
Content-Type: application/json
```

Body:

```json
{
  "url": "https://www.google.com"
}
```

Expected: `201 Created`.

### Test redirect

```http
GET https://quicklinks.test/{code}
```

Expected:

```http
HTTP/1.1 302 Found
Location: https://www.google.com
```

### Check statistics

```http
GET https://quicklinks.test/links/{code}/stats
```

Expected:

```json
{
  "code": "Ab12Cd",
  "visits": 1
}
```

### Check top links

```http
GET https://quicklinks.test/top
```

Expected: JSON array containing popular active links.

---

# Part H – Operational Commands

## 15. Start Local Development Environment

Open Ubuntu:

```bash
sudo systemctl start docker

docker start quicklinks-redis-local

docker exec quicklinks-redis-local redis-cli PING
```

Open Visual Studio and select the `http` profile.

Or run from VS Code terminal:

```powershell
dotnet run --launch-profile http
```

Application:

```text
http://localhost:5000
```

## 16. Manage Deployment

Run these commands from the project root in Ubuntu:

```bash
# View running containers
docker ps

# Stop application
kamal app stop

# Start application
kamal app boot

# View application logs
kamal app logs

# Stop entire Kamal deployment
kamal stop

# Deploy / reconcile application and services
kamal deploy
```

## 17. Important Separation

| Item | Local Development | Deployment |
|---|---|---|
| Application | Visual Studio / VS Code | Docker + Kamal |
| Application URL | `localhost:5000` | `quicklinks.test` |
| Redis | Local Redis container | Kamal Redis accessory |
| Redis connection | `127.0.0.1:6379` | `quicklinks-redis:6379` |
| Debugging | Visual Studio debugger | Docker/Kamal logs |
| Deployment | Not required | `kamal deploy` |

---

# Final Outcome

At the end of Phase 6, we achieved:

- Configured Windows IIS as a reverse proxy.
- Installed URL Rewrite and ARR.
- Enabled ARR proxy and preserved the original host header.
- Configured local hostname resolution using the Windows hosts file.
- Created and trusted a self-signed HTTPS certificate.
- Configured IIS HTTP and HTTPS bindings.
- Forwarded IIS requests to Kamal Proxy inside WSL2.
- Resolved the IIS/Kamal port 443 conflict by moving Kamal Proxy HTTPS to 8443.
- Configured Redis as a Kamal accessory with persistent storage.
- Created a separate local Redis container for development.
- Connected Visual Studio and VS Code to local Redis through environment variables.
- Connected Redis Insight to inspect stored data.
- Verified health checks, URL creation, redirects, statistics, and top-link endpoints through `quicklinks.test`.

**Final request flow:**

```text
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
WSL2 Kamal Proxy (:8080)
       |
       v
QuickLinks Docker Container (:3000)
       |
       v
Deployment Redis (:6379)
```

**Phase 6 completed.**

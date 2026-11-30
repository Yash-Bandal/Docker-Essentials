Docker builds images and runs containers.



Kamal coordinates the deployment lifecycle: building, pushing, pulling, starting, replacing and managing application containers, along with proxy and accessory configuration.

> [!Important]
> One important distinction: Kamal doesn't eliminate rebuilding when your application changes. It automates building and deploying the updated image.


Ruby

- Python → pip → Python packages
- Ruby → gem → Ruby packages
- Ruby → Kamal gem → Kamal CLI

```
Browser
  │
  │ https://quicklinks.test
  ▼
Windows IIS (:443)
  │
  │ Reverse proxy to http://localhost:8080
  ▼
Kamal Proxy (WSL2)
  │
  ▼
QuickLinks API (:3000)

```

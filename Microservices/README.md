# Node.js Microservices – Docker Compose Submission

## 1. Project Overview

This project containerizes the Node.js/Express microservices orchestrated with Docker Compose across a shared bridge network (`microservices-network`), allowing the Gateway Service to route requests to backend services by container service name.


| Service | Container port | Local URL |
|---|---:|---|
| User Service | 3000 | http://localhost:3000 |
| Product Service | 3001 | http://localhost:3001 |
| Order Service | 3002 | http://localhost:3002 |
| Gateway Service | 3003 | http://localhost:3003 |


## 2. Project Structure

```text
submission/
├── user-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── product-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── order-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── gateway-service/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── app.js
│   └── package.json
├── docker-compose.yml
└── README.md
```

## 3. Prerequisites

- **Docker Desktop** (Windows/macOS) or **Docker Engine + Docker Compose plugin** (Linux) installed and running.
- **PowerShell** (or terminal) and **Git** installed.
- `curl.exe` on Windows PowerShell for API testing (`curl` in PowerShell is an alias for `Invoke-WebRequest`).

## 4. Setup and Run Instructions

1. Open a terminal or VS Code terminal in the `submission/` folder (where `docker-compose.yml` is located).
2. Build the images and start all containers:

   ```powershell
   docker compose up --build
   ```

   To run in detached mode (background):

   ```powershell
   docker compose up --build -d
   ```

3. Verify container status and port mappings:

   ```powershell
   docker compose ps
   ```

4. View logs when needed:

   ```powershell
   docker compose logs -f
   ```

5. Stop and clean up containers and networks:

   ```powershell
   docker compose down
   ```

## 5. Testing Each Service

### Browser Checks

- **User Service:** `http://localhost:3000/users` (and `http://localhost:3000/health`)
- **Product Service:** `http://localhost:3001/products` (and `http://localhost:3001/health`)
- **Order Service:** `http://localhost:3002/orders` (and `http://localhost:3002/health`)
- **Gateway Service:** `http://localhost:3003/api/users`, `http://localhost:3003/api/products`, `http://localhost:3003/api/orders`

### Command-Line (`curl.exe`) Checks

```powershell
# Direct service checks
curl.exe http://localhost:3000/users
curl.exe http://localhost:3001/products
curl.exe http://localhost:3002/orders

# Gateway checks
curl.exe http://localhost:3003/api/users
curl.exe http://localhost:3003/api/products
curl.exe http://localhost:3003/api/orders



## 6. Verification Screenshots


1. **Project Structure in VS Code (`submission/`):** Shows `gateway-service`, `order-service`, `product-service`,       ` user-service`, `docker-compose.yml`, and `README.md`.
![Project Structure](image.png)
2. **Docker Desktop Containers View:** Shows the `submission` stack running with ` user-service` (`3000:3000`), `order-service` (`3002:3002`), `product-service` (`3001:3001`), and `gateway-service` (`3003:3003`).
![Docker Desktop Containers View](image-1.png)
3. **`docker compose ps` Terminal Output:** Confirms all four containers are `Up` with ports mapped to `0.0.0.0:3000`–`3003`.
![Docker compose Terminal Output](image-2.png)
4. **`curl.exe` Direct Service Responses:** Shows JSON responses for `localhost:3000/users` (John Doe, Jane Smith), `localhost:3001/products` (Laptop, Phone), and `localhost:3002/orders` (`[]`).
![Curl Response](image-3.png)
5. **Browser Endpoint Responses:** Confirms `http://localhost:3000/users`, `http://localhost:3001/products`, and `http://localhost:3002/orders` load cleanly in the browser.
![user](image-4.png)
![Products](image-5.png)
![Order](image-6.png)

## 7. Troubleshooting Tips

- **Docker daemon not running:** Start Docker Desktop and wait for the engine status to show ready before running `docker compose`.
- **Port conflict (`3000`–`3003` already in use):** Stop conflicting local Node processes or adjust the left-hand host port in `docker-compose.yml` (e.g., `"3010:3000"`).
- **Gateway routing errors:** Confirm all services are `Up` via `docker compose ps`, check logs with `docker compose logs gateway-service`, and verify internal calls use service names rather than `localhost`.
- **Code or Dockerfile changes not appearing:** Rebuild images with `docker compose up --build`.

## 8.  GitHub submission

1. Fork the instructor-provided repository on GitHub.
2. Copy the completed submission files into the appropriate repository location, keeping the original service source files.
3. Commit and push your changes to your fork.
4. Submit the URL of your forked repository along with the ZIP file.

Example Git commands (run from your cloned fork):

```powershell
git add .
git commit -m "Add Dockerfiles and Docker Compose for microservices"
git push origin main
```
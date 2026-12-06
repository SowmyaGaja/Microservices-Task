# Microservices Application – Docker Compose

## Overview

This project containerizes four Node.js/Express microservices provided in the source repository:

| Service | Container port | Local URL |
|---|---:|---|
| User Service | 3000 | http://localhost:3000 |
| Product Service | 3001 | http://localhost:3001 |
| Order Service | 3002 | http://localhost:3002 |
| Gateway Service | 3003 | http://localhost:3003 |

The Gateway forwards requests to the User, Product, and Order services. All containers join the same user-defined Docker bridge network, so services can communicate using their Compose service names.

## Project structure

```text
submission/
├── user-service/
│   ├── Dockerfile
│   └── .dockerignore
├── product-service/
│   ├── Dockerfile
│   └── .dockerignore
├── order-service/
│   ├── Dockerfile
│   └── .dockerignore
├── gateway-service/
│   ├── Dockerfile
│   └── .dockerignore
├── docker-compose.yml
└── README.md
```

The original `app.js` and `package.json` files must remain in each service folder alongside its Dockerfile. They are part of the supplied source code and are required by the Docker build.

## Prerequisites

- Docker Desktop installed and running (Windows/macOS) or Docker Engine with the Compose plugin (Linux).
- The supplied service source files (`app.js` and `package.json`) copied into their matching folders in this `submission` directory.

## Build and start all services

Open PowerShell in the `submission` directory and run:

```powershell
docker compose up --build
```

To run the containers in the background:

```powershell
docker compose up --build -d
```

Check running containers:

```powershell
docker compose ps
```

View logs:

```powershell
docker compose logs
```

Follow logs for one service:

```powershell
docker compose logs -f gateway-service
```

## Test each service

Open these URLs in a browser:

- User health: http://localhost:3000/health
- Users: http://localhost:3000/users
- Product health: http://localhost:3001/health
- Products: http://localhost:3001/products
- Order health: http://localhost:3002/health
- Orders: http://localhost:3002/orders
- Gateway health: http://localhost:3003/health
- Gateway users: http://localhost:3003/api/users
- Gateway products: http://localhost:3003/api/products
- Gateway orders: http://localhost:3003/api/orders

### Test with PowerShell

```powershell
Invoke-RestMethod http://localhost:3000/health
Invoke-RestMethod http://localhost:3000/users
Invoke-RestMethod http://localhost:3001/products
Invoke-RestMethod http://localhost:3002/orders
Invoke-RestMethod http://localhost:3003/api/users
Invoke-RestMethod http://localhost:3003/api/products
Invoke-RestMethod http://localhost:3003/api/orders
```

Create an order through the Gateway:

```powershell
$body = @{ userId = 1; productId = 1 } | ConvertTo-Json
Invoke-RestMethod -Uri http://localhost:3003/api/orders -Method Post -ContentType "application/json" -Body $body
```

Then list orders:

```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```

The order service stores orders in memory. Orders are therefore not persistent and will be cleared when that service container is recreated.

## Stop and clean up

Stop the containers:

```powershell
docker compose down
```

To stop containers and remove the Compose-created network, use the same command. To rebuild images after changing source files:

```powershell
docker compose up --build
```

## Troubleshooting

1. **Docker daemon is not running:** Start Docker Desktop and wait until it reports that Docker is running.
2. **Port already allocated:** Another application may be using ports 3000–3003. Stop that application or change the host-side port in `docker-compose.yml`.
3. **Build cannot find `package.json` or `app.js`:** Confirm that the original source files are in the matching service folder beside its Dockerfile.
4. **Gateway returns an error:** Check all backend containers with `docker compose ps` and inspect logs using `docker compose logs user-service product-service order-service gateway-service`.
5. **A code or dependency change is not reflected:** Run `docker compose down` followed by `docker compose up --build`.
6. **View container output:** Use `docker compose logs -f <service-name>`.

## Screenshots for assignment submission

After running the application successfully on your own computer, capture and add genuine screenshots showing:

1. `docker compose ps` with all four containers running.
2. Browser output for the User and Product endpoints.
3. Browser output for the Gateway endpoints (for example `/api/users` and `/api/products`).
4. A successful POST request creating an order and the subsequent GET response.

Insert the screenshots below or add them to a `screenshots/` folder and link them here. Screenshots are intentionally not fabricated; capture them after local validation.

## GitHub submission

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

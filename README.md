# Microservices Application - Docker & Docker Compose

## 1. Project Overview

This project demonstrates how to containerize a Node.js microservices application using Docker and Docker Compose.

The application consists of four independent services:

- **User Service** – Manages user information.
- **Product Service** – Provides product information.
- **Order Service** – Creates and retrieves orders.
- **Gateway Service** – Acts as a single entry point and forwards requests to the other services.

Docker Compose manages all four services and connects them through a shared bridge network.

## 2. Project Structure

```text
Microservices-Task/
│
├── README.md
│
└── Microservices/
    ├── docker-compose.yml
    │
    ├── user-service/
    │   ├── app.js
    │   ├── package.json
    │   └── Dockerfile
    │
    ├── product-service/
    │   ├── app.js
    │   ├── package.json
    │   └── Dockerfile
    │
    ├── order-service/
    │   ├── app.js
    │   ├── package.json
    │   └── Dockerfile
    │
    └── gateway-service/
        ├── app.js
        ├── package.json
        └── Dockerfile
```

## 3. Prerequisites

Install the following tools:

- Node.js
- Docker Desktop
- Docker Compose

Verify the installations:

```powershell
node --version
docker --version
docker compose version
```

Make sure Docker Desktop is running before executing Docker commands.

## 4. Service Details and Port Mapping

| Service | Port | Description |
|---|---:|---|
| User Service | 3000 | User information |
| Product Service | 3001 | Product information |
| Order Service | 3002 | Order management |
| Gateway Service | 3003 | API Gateway |

## 5. Docker Configuration

Each service contains its own Dockerfile.

The Dockerfiles use:

- Node.js 20 Alpine as the base image.
- `/app` as the working directory.
- `npm install` to install dependencies.
- The appropriate service port.
- `node app.js` to start the application.

Docker Compose defines all four services, their build contexts, port mappings, and a shared bridge network.

The Gateway depends on the User, Product, and Order services.

Services communicate internally using Docker Compose service names:

```text
http://user-service:3000
http://product-service:3001
http://order-service:3002
```

## 6. Build and Start the Application

Navigate to the Microservices directory:

```powershell
cd Microservices
```

Build the images and start all services:

```powershell
docker compose up --build -d
```

Check the running containers:

```powershell
docker compose ps
```

View service logs:

```powershell
docker compose logs
```

View logs for a particular service:

```powershell
docker compose logs gateway-service
```

## 7. API Endpoints and Testing

### User Service

Base URL: `http://localhost:3000`

Health check:

```text
GET http://localhost:3000/health
```

List users:

```text
GET http://localhost:3000/users
```

### Product Service

Base URL: `http://localhost:3001`

Health check:

```text
GET http://localhost:3001/health
```

List products:

```text
GET http://localhost:3001/products
```

### Order Service

Base URL: `http://localhost:3002`

Health check:

```text
GET http://localhost:3002/health
```

List orders:

```text
GET http://localhost:3002/orders
```

Create an order:

```http
POST http://localhost:3002/orders
Content-Type: application/json

{
  "userId": 1,
  "productId": 2
}
```

### Gateway Service

Base URL: `http://localhost:3003`

Health check:

```text
GET http://localhost:3003/health
```

Get users:

```text
GET http://localhost:3003/api/users
```

Get products:

```text
GET http://localhost:3003/api/products
```

Get orders:

```text
GET http://localhost:3003/api/orders
```

Create an order through the Gateway:

```http
POST http://localhost:3003/api/orders
Content-Type: application/json

{
  "userId": 1,
  "productId": 2
}
```

### Testing with PowerShell

Example health check:

```powershell
Invoke-RestMethod http://localhost:3003/health
```

Example: Create an order through the Gateway:

```powershell
$body = @{
    userId = 1
    productId = 2
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri http://localhost:3003/api/orders `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

## 8. Stop the Application

Stop all Compose services:

```powershell
docker compose down
```

This stops and removes the Compose containers and network. It does not delete the built images.

To start the application again:

```powershell
docker compose up -d
```

## 9. Troubleshooting

**Docker Desktop is not running**

Start Docker Desktop and verify:

```powershell
docker info
```

**Port already in use**

Check running containers:

```powershell
docker ps
```

Check whether another application is using the required host port.

**Container is not running**

Inspect the container status:

```powershell
docker compose ps
```

Check its logs:

```powershell
docker compose logs <service-name>
```

**Gateway cannot communicate with another service**

Verify that all services are connected to the shared Docker Compose network and that the Gateway uses the correct service names and container ports.

Rebuild and restart if necessary:

```powershell
docker compose up --build -d
```

**Orders disappear after restarting**

The current Order Service stores orders in an in-memory array. Orders are not persisted in a database and are lost when the application process restarts.

## 10. Conclusion

This project demonstrates:

- Containerization of Node.js microservices using Docker.
- Creation of individual Docker images.
- Docker Compose orchestration.
- Port mapping and container networking.
- Inter-service communication using Docker service-name DNS.
- API testing using GET and POST requests.

All four services were successfully built, started, and tested using Docker Compose.
## Screenshots

### 1. Docker Compose - All Services Running
![Docker Compose Services](screenshots/01-docker-compose-ps.png)

### 2. Gateway - User Service
![User Service](screenshots/02-gateway-users.png)

### 3. Gateway - Product Service
![Product Service](screenshots/03-gateway-products.png)

### 4. Create Order through Gateway
![Create Order](screenshots/04-create-order.png)

### 5. Retrieve Order through Gateway
![Retrieve Order](screenshots/05-retrieve-order.png)

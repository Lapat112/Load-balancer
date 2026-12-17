# Load Balancer

## Overview

Load Balancer is a system designed to distribute incoming requests from users to multiple API Gateway servers using **Nginx** as an intermediary to receive and distribute requests through the **Round Robin** algorithm.

The system supports three (simulated) API Gateway servers running on different ports: `8001`, `8002`, and `8003` to distribute incoming traffic and support multiple server instances running simultaneously.

## System Architecture

The system uses Nginx as a Load Balancer to receive requests from users and distribute them across all three API Gateway servers.

<img width="1356" height="703" alt="image" src="https://github.com/user-attachments/assets/1aaec936-c0b7-4d80-bebd-3468544e97ae" />

**System Request Flow**

Client → Nginx Load Balancer → API Gateway 1 / API Gateway 2 / API Gateway 3 → Backend Services

## Features

- **Load Balancing:** Distributes incoming requests from users across multiple API Gateway servers.
- **Round Robin:** Uses the Round Robin algorithm to distribute requests sequentially across servers.
- **Multiple Gateway Instances:** Supports three API Gateway servers running on separate ports.
- **Reverse Proxy:** Uses Nginx as an intermediary to receive and forward requests to API Gateway servers.
- **Scalable Architecture:** Designed to allow additional API Gateway instances to support increasing request traffic.

## Technologies Used

- **Nginx:** Used as a Load Balancer and Reverse Proxy.
- **API Gateway:** Handles incoming requests and forwards them to Backend Services.

## Installation

### 1. Install Nginx

Install Nginx on the machine used to run the Load Balancer.

### 2. Configure Nginx

Configure Nginx for all three API Gateway servers and set up request distribution using the Round Robin algorithm.

## Running the Load Balancer

Start Nginx after completing the configuration.

```bash
nginx.exe
```

To verify the Nginx configuration file, use the following command:

```bash
nginx -t
```

To reload the Nginx configuration, use the following command:

```bash
nginx -s reload
```

## API Gateway Configuration

The system connects to three API Gateway servers, each running on the following ports:

| API Gateway | Port |
|---|---|
| API Gateway 1 | 8001 |
| API Gateway 2 | 8002 |
| API Gateway 3 | 8003 |

Nginx distributes requests across the API Gateway servers sequentially using the Round Robin algorithm.

## How It Works

1. The user sends a request to the Nginx Load Balancer.
2. Nginx receives the request and checks the Upstream configuration.
3. Nginx distributes the request across all three API Gateway servers sequentially using the Round Robin algorithm.
4. The API Gateway that receives the request processes it and forwards it to the relevant Backend Service.
5. The Backend Service sends the response back to the API Gateway.
6. The API Gateway sends the response back to the user through Nginx.

# Link Git

### CareerHub
[CareerHub](https://github.com/Lapat112/CareerHub)

### WarehouseManager
[WarehouseManager](https://github.com/Lapat112/WarehouseManager)

### API-Gateway
[API-Gateway](https://github.com/Lapat112/API-Gateway)

### ShowData
[ShowData](https://github.com/Lapat112/ShowData)

### Upload
[Upload](https://github.com/Lapat112/Upload)

### History
[History](https://github.com/Lapat112/History)

## ER Diagram CareerHub
<img width="823" height="669" alt="image" src="https://github.com/user-attachments/assets/6156d493-d9e2-4cd0-9ebb-2572e7907c17" />


# Next Version

<img width="1269" height="547" alt="image" src="https://github.com/user-attachments/assets/ba5dae30-9903-4736-acdf-b8b7e8bffad0" />

# Softy Pinko Docker

A project that demonstrates Docker concepts by containerizing a full-stack web application with a Flask API back-end and an Nginx-served front-end, progressing from a single container to a multi-container setup with a reverse proxy and load balancing.

## Tasks

### Task 0 - Simple Docker Image
Create a Dockerfile based on Ubuntu that echoes "Hello, World!" when run.

### Task 1 - Flask API Server
Extend the Dockerfile to install Python3, pip3, and Flask, and run a Flask API server on port 5252 with a `/api/hello` endpoint.

### Task 2 - Front-End and Back-End Separation
Split the project into separate `back-end` and `front-end` directories. The front-end uses Nginx to serve static HTML content from the `softy-pinko-front-end` repository.

### Task 3 - Connecting Front-End to Back-End
Enable CORS on the Flask API using `flask-cors`, and add JavaScript to the front-end to fetch dynamic data from the back-end API.

### Task 4 - Docker Compose
Use a `docker-compose.yml` file to orchestrate both containers, making it easy to build and run the full application with a single command.

### Task 5 - Proxy Server
Add an Nginx proxy server that sits in front of both services. All client traffic goes through the proxy on port 80, which routes to the front-end or back-end based on the URL path.

### Task 6 - Load Balancing
Scale the back-end to multiple instances using Docker Compose's `--scale` flag. Nginx acts as a load balancer using the Round-Robin algorithm.

## Usage

Each task has its own directory. To run a task:

```bash
cd taskN
docker-compose build
docker-compose up
```

For task6 with 2 API servers:
```bash
docker-compose up --scale back-end=2
```

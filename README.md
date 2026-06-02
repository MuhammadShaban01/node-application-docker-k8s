# Simple Node.js Docker & Kubernetes App

This project demonstrates:
- Node.js simple HTTP server
- Docker containerization
- Kubernetes deployment

## Run with Docker
```bash
docker build -t simple-node-app .
docker run -p 3000:3000 simple-node-app
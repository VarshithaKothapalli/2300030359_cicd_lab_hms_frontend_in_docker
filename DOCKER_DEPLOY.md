# Docker Deployment Guide - Hospital Management System Frontend

## Overview
This guide explains how to deploy your React + Vite frontend using Docker.

## Prerequisites
- Docker installed ([Download Docker](https://www.docker.com/products/docker-desktop))
- Docker Compose installed (included with Docker Desktop)

## Files Included

### 1. **Dockerfile**
- Multi-stage build for optimized production image
- Stage 1: Builds the React application with Node.js
- Stage 2: Serves the application using Nginx

### 2. **nginx.conf**
- Production-grade Nginx configuration
- Includes gzip compression
- Caching rules for static assets
- React Router support (SPA routing)
- Security headers

### 3. **.dockerignore**
- Excludes unnecessary files from the Docker build
- Reduces image size

### 4. **docker-compose.yml**
- Easy orchestration for local testing
- Can be extended for multi-container setups

## Quick Start

### Option 1: Using Docker Compose (Recommended)

```bash
# Build and run the container
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the container
docker-compose down
```

The application will be available at `http://localhost`

### Option 2: Using Docker Directly

#### Build the image
```bash
docker build -t hospital-frontend:1.0 .
```

#### Run the container
```bash
docker run -d -p 80:80 --name hospital-frontend hospital-frontend:1.0
```

#### Stop the container
```bash
docker stop hospital-frontend
docker rm hospital-frontend
```

## Environment Variables

If your frontend needs environment variables (API URLs, etc.):

### For Development Build
Create a `.env` file in the root directory:
```
VITE_API_URL=http://localhost:5000
```

### For Docker Build
The variables are baked into the build. To use dynamic variables:
1. Create a `.env.docker` file with your settings
2. Modify the Dockerfile to pass environment variables

## Customization

### Change Port
Edit `docker-compose.yml`:
```yaml
ports:
  - "8080:80"  # Change 8080 to your desired port
```

Or with Docker directly:
```bash
docker run -d -p 8080:80 hospital-frontend:1.0
```

### Connect to Backend
If you have a backend service, uncomment in `docker-compose.yml`:
```yaml
environment:
  - VITE_API_URL=http://hospital-backend:5000
depends_on:
  - hospital-backend
```

Then add your backend service to the compose file.

## Deployment Platforms

### AWS (ECS)
```bash
# Push to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker tag hospital-frontend:1.0 123456789.dkr.ecr.us-east-1.amazonaws.com/hospital-frontend:1.0
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/hospital-frontend:1.0
```

### Docker Hub
```bash
docker tag hospital-frontend:1.0 yourusername/hospital-frontend:1.0
docker login
docker push yourusername/hospital-frontend:1.0
```

### Google Cloud Run
```bash
gcloud builds submit --tag gcr.io/PROJECT-ID/hospital-frontend
gcloud run deploy hospital-frontend --image gcr.io/PROJECT-ID/hospital-frontend --platform managed
```

### Azure Container Registry
```bash
az acr build --registry myregistry --image hospital-frontend:1.0 .
```

## Verification

### Check if container is running
```bash
docker ps
```

### View logs
```bash
docker logs hospital-frontend
```

### Test the application
- Open browser: `http://localhost`
- Check health: `http://localhost/health`

## Production Best Practices

1. **Image Security**
   - Use specific Alpine versions
   - Scan images: `docker scan hospital-frontend:1.0`

2. **Resource Limits** (docker-compose.yml)
   ```yaml
   services:
     hospital-frontend:
       deploy:
         resources:
           limits:
             cpus: '1'
             memory: 512M
   ```

3. **Health Checks** (docker-compose.yml)
   ```yaml
   services:
     hospital-frontend:
       healthcheck:
         test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/health"]
         interval: 30s
         timeout: 10s
         retries: 3
   ```

4. **Logging**
   - Check logs: `docker logs hospital-frontend`
   - Use log drivers for centralized logging

5. **Updates**
   - Rebuild image: `docker build -t hospital-frontend:2.0 .`
   - Update and restart container

## Troubleshooting

### Container exits immediately
```bash
docker logs hospital-frontend
```

### Port already in use
```bash
# Find process using port 80
netstat -ano | findstr :80
# Kill process (Windows)
taskkill /PID <PID> /F
```

### Build fails
```bash
# Clear Docker cache
docker system prune -a
# Rebuild
docker build -t hospital-frontend:1.0 .
```

### Frontend can't connect to backend
- Check backend is running and accessible
- Verify `VITE_API_URL` in environment
- Check Docker network connectivity

## Cleanup

```bash
# Remove container
docker rm hospital-frontend

# Remove image
docker rmi hospital-frontend:1.0

# Remove all unused Docker resources
docker system prune -a
```

## Additional Resources
- [Docker Documentation](https://docs.docker.com/)
- [Vite Build Guide](https://vitejs.dev/guide/build.html)
- [Nginx Documentation](https://nginx.org/en/docs/)

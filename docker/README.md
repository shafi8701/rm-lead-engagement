# docker

Docker Compose files and shared base images.

- `docker-compose.yml`: all services
- `docker-compose.dev.yml`: local overrides (ports, mounts)
- `base-images/`: shared base Dockerfiles

Each service keeps its own Dockerfile in its folder. Open decision: plain Docker on EC2 vs ECS on EC2.

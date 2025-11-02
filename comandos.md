# Buildear
```bash
docker build .
docker build -t <image-name> .
```

# Run
```bash
docker run --name <name> # Crea y ejecuta un contenedor a partir de una imagen
```

# Start and stop
```bash
docker start <container-name> # Comenzar a ejecutar aun contenedor
docker stop <container-name>  # Parar un contenedor
```

# List
```bash
docker ps               # List all running containers
docker container ls     # List running containers
docker image ls         # List local images
docker images           # List local images
docker container ls -a  # List all containers
docker volume ls
```

# Remove
```bash
docker rmi <image-tag>      # Remove image by id
docker rm <container-name>  # Remove container by name
docker volume rm my_volume_name
docker volume prune # remove all unused volumes
```

# Data
```bash
docker container stats
docker logs <container_name>
```

# Ejecucion dentro del contenedor
```bash
docker exec <container_name> command # Ejecuta el comando dentro del contenedor
```

# Compose
```bash
docker compose up
docker compose down
```

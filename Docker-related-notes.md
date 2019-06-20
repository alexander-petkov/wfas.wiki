This is intended as a placeholder for Docker-related notes

### Removing containers, images, and volumes
This is a heplfull list of Docker commands:

https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes

### Initialize a Docker swarm

Use "docker swarm init" to initialize a swarm, or "docker swarm join" to add nodes. 

### Deploying a Docker stack
Geoserver and Postgres/Postgis stacks are curently deployed on VM instances running Ubuntu 19.04, and configured as a docker swarm. 
```
sudo docker stack deploy -c docker-compose.yml pg_stack
sudo docker stack deploy -c docker-geoserver.stack.yml gs_stack
```
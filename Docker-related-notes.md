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

### Dockerfile best practices:
https://www.docker.com/blog/intro-guide-to-dockerfile-best-practices/?mkt_tok=eyJpIjoiTlRFd056Vm1OMk5sWldKbSIsInQiOiJCMUUrekV3a1NneVI5a3hwNE9zZ2lmWWJSQ1JZc2o3dUF2RVJpTVJ1eHN2WUszTWNoQUs1M3F2WlRSMzJmckpqK0VEZTRhcGc1K0dvYzlrNjZiVk1mT1Q5NldwM21ZeUZRR1c0bmRqcVBDXC82Nk9GRWs2T3NPam5XZW5jNFhPa0IifQ%3D%3D
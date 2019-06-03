Here I will document the steps I took along with any issues encountered during deployment of a Geoserver cluster with Docker. 

### Initialize a Docker swarm and add nodes

A Docker swarm is based on a manager/worker node structure, where the nodes are either physical machines or virtual instances. 

1. I initialized 3 instances on the Plume Openstack cluster, using the Ubuntu 19.04 Disco image. 
1. Next, I installed docker

`sudo apt update`

`sudo apt install docker.io`

3. Then initialized the swarm:

`sudo docker swarm init --advertise-addr <MANAGER-IP>`
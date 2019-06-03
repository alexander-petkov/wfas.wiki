Here I will document the steps I took along with any issues encountered during deployment of a Geoserver cluster with Docker. 

### Initialize a Docker swarm and add nodes

A Docker swarm is based on a manager/worker node structure, where the nodes are either physical machines or virtual instances. 

1. I created 3 instances on the Plume Openstack cluster, using the Ubuntu 19.04 Disco image. 

![](https://raw.githubusercontent.com/alexander-petkov/wfas/master/random%20files/Screenshot%20from%202019-06-03%2003-24-22.png)

1. Next, I installed docker on each of the nodes:

`sudo apt update`

`sudo apt install docker.io`

3. Then initialized the swarm:

`sudo docker swarm init --advertise-addr <MANAGER-IP>`

4. Added the worker nodes:

`sudo docker swarm join --token sometoken <MANAGER-IP/MANAGER PORT>`

5. Created a local image repository:

`sudo docker service create --name registry --publish 5000:5000 registry:2`
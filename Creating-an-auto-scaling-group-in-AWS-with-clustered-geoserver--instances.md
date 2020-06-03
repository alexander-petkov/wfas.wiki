This page is for notes on creating an auto scaling group in AWS to run geoserver instances in a cluster. 

The following steps need to happen upon instance initializaion and termination.
On starting up:
1. Attach the shared EBS volume, where Geoserver data resides.
2. Join the Docker swarm. 
3. Start a docker service on this node,perhaps using constraints. 
4. Accept requests during lifecycle.

On termination:
5. Remove docker service
6. Demote node on docker swarm
7. Leave docker swarm
8. Detach EBS volume. 
9. Remove instance from load balancer? 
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

### Build images and deploy the stack

I based this stack on the [activemq Dockerfile](https://github.com/groldan/2019_foss4g-ar_taller_geoserver/blob/master/docker/geoserver/Dockerfile) from G Roldan's 2019 FOSS4G presentation, and the kartoza/geoserver docker image. 

1. Some customizations were necessary, hence the need for the local registry in Step 5 above. Most notably, these customizations were:

* Modifying the path for the GEOSERVER_DATA_DIR environment variable to match the path specified in the kartoza/geoserver image:

`ENV GEOSERVER_DATA_DIR /opt/geoserver/data_dir`

* Adding the jms-clustering plugin to the list of extensions in the setup.sh script for the kartoza/geoserver image:

`geoserver-${GS_VERSION:0:4}-SNAPSHOT-jms-cluster-plugin.zip`

There were a few other changes, such as geoserver download URL since the public server rebuild, and creation of directories. I should include a file with my changes.

2. Build the Docker images:

`sudo docker build --tag 'localhost:5000/geoserver:2.15.1' .`

`sudo docker build --tag 'localhost:5000/activemqbroker:2.15.1' .`

Following a successful build, these iamges should now be listed with `sudo docker image ls`

3. Push these images to the local registry:

`sudo docker push localhost:5000/geoserver:2.15.1`
  
`sudo docker push localhost:5000/activemqbroker:2.15.1`

4. Finally, deploy the stack:

`sudo docker stack deploy -c docker-geoserver.stack.yml gs_stack`

5. Inspect the status of the deployment

`sudo docker stack ps gs_stack`

![](https://raw.githubusercontent.com/alexander-petkov/wfas/master/random%20files/Screenshot%20from%202019-06-03%2004-47-56.png)

`sudo docker service ls`

![](https://raw.githubusercontent.com/alexander-petkov/wfas/master/random%20files/Screenshot%20from%202019-06-03%2004-48-12.png)

### Materials I used 

* Gabriel Roldan's 2019 FOSS4G presentation on Geoserver clustering (in Spanish):

https://groldan.github.io/2019_foss4g-ar_taller_geoserver/

* The lengthy tutorial pages on this topic from Geosolutions:

https://geoserver.geo-solutions.it/edu/en/clustering/clustering/active/index.html

* Gabriel Roldan's thread on the Geoserver mailing list

http://osgeo-org.1560.x6.nabble.com/Geoserver-and-JMS-clustering-td5403395.html

* GeoServer Clustering Revisited: Getting Your Docker On

https://vimeo.com/246199046

* Trial and error

### Some peculiarities

I haven't been able to leverage Docker's built-in routing mesh and load balancing capabilities so far. In order to get clustering working, I resorted to using the "host" networking mode. Maybe I need to change the connection type to the broker on all cluster instances. 

* Front end proxy/load ballancer. 

HAProxy (in my case, deployed on a separate VM) requires manual config, which is not optimal. 

Traeffic seems to be the currently widely acceppted and actively developed solution. It is pretty complicated to configure. But, if any services are scaled, it is dynamically reconfigured. Also, I had problems with having a session persist on the Master Geoserver instance. 

dockercloud/haproxy is also capable of dynamic configuration. However, it is not being developed actively anymore.
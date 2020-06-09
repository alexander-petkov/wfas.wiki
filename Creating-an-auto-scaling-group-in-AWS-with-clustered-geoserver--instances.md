This page is for notes on creating an auto scaling group in AWS to run geoserver instances in a cluster. 

The following steps need to happen upon instance initializaion and termination.

Execute actions on starting up:

1. Attach the shared EBS volume, where Geoserver data resides.
2. Join the Docker swarm. 
3. Start a docker service on this node,using constraints.

User data script that accomplishes steps 1-3:

```
#!/bin/bash
#sudo aws ec2 attach-volume \
#  --volume-id vol-id \
#   --instance-id `curl "http://169.254.169.254/latest/meta-data/instance-id"` \
#  --device /dev/sdf
#sudo mount /dev/sdf /mnt/cephfs
sudo mount -t nfs -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport \
   efs-vol-addr:/ /mnt/cephfs 
sudo systemctl enable docker
sudo systemctl start docker
sudo docker swarm join \
   --token sometoken masternodeip
sudo docker service create \
  --network gs_stack_default \
  --constraint node.hostname==`uname -n` \
  --env CLUSTER_CONFIG_DIR=/opt/geoserver/data_dir/cluster/slave1 \
  --env instanceName=`uname -n|cut -d '.' -f 1` \
  --env GEOSERVER_LOG_LOCATION=/opt/geoserver/logs/geoserver.log \
  --env COOKIE="JSESSIONID prefix" \
  --env GWC_DISKQUOTA_DISABLED="true" \
  --env GWC_METASTORE_DISABLED="true" \
  --publish mode=host,target=8080,published=8081 \
  --mount type=bind,source=/mnt/cephfs/geoserver/data_dir,target=/opt/geoserver/data_dir \
  --mount type=bind,source=/mnt/cephfs,target=/mnt/cephfs \
  --name geoserver-`uname -n|cut -d '.' -f 1` \
  wfas/wfas-repo:geoserver-2.16.2
```
Execute action upon termination:

5. Remove docker service
6. Demote node on docker swarm
7. Leave docker swarm
8. Detach EBS volume. 
9. Remove instance from load balancer? 

Tutorials on running commands upon termination:

* [Using Auto Scaling lifecycle hooks, Lambda, and EC2 Run Command](https://github.com/aws-samples/aws-lambda-lifecycle-hooks-function)
* [Run code before terminating an EC2 Auto Scaling instance](https://aws.amazon.com/blogs/infrastructure-and-automation/run-code-before-terminating-an-ec2-auto-scaling-instance/)
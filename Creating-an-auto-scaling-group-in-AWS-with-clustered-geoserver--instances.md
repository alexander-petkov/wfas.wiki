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
* [Amazon EC2 Auto Scaling lifecycle hooks...](https://blog.fourninecloud.com/auto-scaling-lifecycle-hooks-to-export-server-logs-when-instance-terminating-58e06d7c0d6a)

Steps taken, following the [last guide](https://blog.fourninecloud.com/auto-scaling-lifecycle-hooks-to-export-server-logs-when-instance-terminating-58e06d7c0d6a) in the list above:
1. Create an SNS Topic (WFASInstanceTerminationTopic)
--topic arn: arn:aws:sns:us-west-2:492864949254:WFASInstanceTerminationTopic
TODO: How to delete subscriptions?

2. Create IAM roles for instance and lambda function.

--create policy: apetkov_EC2AutoScaleWithSNSPolicy

--create the EC2 Instance Role: apetkov-EnablesEC2ToAccessSystemsManagerRole

--create the IAM Role for AWS Lambda function: apetkov_AWSLambdaFunctionRole

--create/edit the lifecycle hook in the autoscale group: act-on-terminate

--create a document using the system manager console: act-on-terminate-document

* The system Manager Console address:
https://us-west-2.console.aws.amazon.com/systems-manager/home?region=us-west-2#
 Go to Shared Resources/Documents, then "Create Command or Session":
```
{
  "schemaVersion": "2.2",
  "description": "Command Document Example JSON Template",
  "parameters": {
    "Message": {
      "type": "String",
      "description": "Example",
      "default": "Hello World"
    }
  },
  "mainSteps": [
    {
      "action": "aws:runShellScript",
      "name": "executeOnTerminate",
      "inputs": {
        "timeoutSeconds": "60",
        "runCommand": [
          "#!/bin/bash ",
          "INSTANCE=`uname -n|cut -d '.' -f 1`",
          "sudo docker service rm geoserver-${INSTANCE}",
          "sudo docker node demote `sudo docker node inspect self --pretty|head -n 1|cut -f 4`",
          "sudo docker swarm leave",
          "sudo umount /mnt/cephfs"
        ]
      }
    }
  ]
}
```

I think I need to modify the commands to template below, and put all commands in the default section:

```
{
  "schemaVersion": "2.2",
  "description": "aws:runShellScript",
  "parameters": {
    "commands": {
      "type": "String",
      "description": "(Required) The commands to run or the path to an existing script on the instance.",
      "default": "echo Hello World"
    }
  },
  "mainSteps": [
    {
      "action": "aws:runShellScript",
      "name": "runShellScript",
      "inputs": {
        "timeoutSeconds": "60",
        "runCommand": [
          "{{ commands }}"
        ]
      }
    }
  ]
}
```

--create a lambda function: WFASLambdaTerminateFunction

--create a Cloudwatch Event Rule, and attach the Lambda function to it: WFASExecuteOnTerminateRule

Cloudwatch sources:

1. [Configuring CloudWatch Events for Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/rc-cwe.html#rc-cwe-target)
2. [Running Automation workflows with triggers using CloudWatch Events](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-cwe-target.html)
3. [Create Alarms to Stop, Terminate, Reboot, or Recover an Instance](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/UsingAlarmActions.html)

Auto-scale links:
1. [Tutorial: Set Up a Scaled and Load-Balanced Application](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-register-lbs-with-asg.html#as-register-lbs-create-lc-console)
2. [Auto Scaling Lifecycle](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroupLifecycle.html)
3. [Controlling Which Auto Scaling Instances Terminate During Scale In](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-instance-termination.html#default-termination-policy)

Run SSM commands:
1. [Walkthrough: Use the AWS CLI with Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/walkthrough-cli.html)

**TODO:**

- [x] Attach a load balancer to the auto scaling group. 

- [x] Change security policy to allow docker ports. I also added a port for Postgres

- [x] Find the best/fastest storage solution for the WFAS volume. **UPDATE**: for now settled on EBS volume shared via NFS

- [x] Update launch template for volume share. 

- [x] Change instance type to c5a.2xlarge $0.308 per hour).

- [ ] Remove EFS volume.

- [ ] Build alpine-based Geoserver Docker container.

** UPDATE:** I think I will go with a EBS volume which is NFS exported to other clients. Mount command for the template:

```bash
mount -t nfs -o nfsvers=4,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 master-addr:/mnt/tmp /mnt/tmp
```
Some performance metrics for EBS vs EFS:

Writing test: 1G file over 10 iterations
```
for i in `seq 1 10`;do dd if=/dev/zero of=/mnt/tmp/test1.img bs=1G
count=1 oflag=dsync;done
```
EBS: 340 MB/s
EFS: 102 MB/s

Reading test: drop caches and then read 1G file:
```
echo 3 | sudo tee /proc/sys/vm/drop_caches
time dd if=/mnt/tmp/test1.img of=/dev/null bs=8k
```
EBS: 622 MB/s
EFS: 108 MB/s

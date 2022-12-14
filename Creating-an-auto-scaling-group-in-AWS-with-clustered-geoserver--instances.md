This page is for notes on creating an auto scaling group in AWS to run geoserver instances in a cluster. 

### Initial assumtions:
There are some prerequisites prior to creating the geoserver autoscaling group.
1. A VM with Geoserver master node is running, and a Docker swarm is initialized.
2. The WFAS data volume is exported via NFS. 
3. The **geoserver-instances** target group exists.
4. A load balancer with port redirect and forward rules to the **geoserver-instances** target group is defined.

### Autoscaled startup and termination
 
The following steps need to happen upon instance initializaion and termination.

#### Actions upon starting up:

1. Attach the NFS-shared EBS volume, where Geoserver data resides.
2. Join the Docker swarm. 
3. Start a docker service on this node, using constraints.

#### Step 1.Create a Launch Template that accomplishes steps 1-3 (EC2 console->Launch Templates->Create a Launch Template):

```
#!/bin/bash
#sudo aws ec2 attach-volume \
#  --volume-id vol-0d6ae04f7c307f7f1 \
#   --instance-id `curl "http://169.254.169.254/latest/meta-data/instance-id"` \
#  --device /dev/sdf
#sudo mount /dev/sdf /mnt/cephfs
#add gw to the outside world
sudo route add default gw 10.50.0.167 eth0
sudo yum install -y docker nfs-utils amazon-ssm-agent
sudo /sbin/start amazon-ssm-agent
sudo mkdir /mnt/cephfs
sudo mount -t nfs \
   -o nfsvers=4,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 \
   10.50.0.44:/mnt/cephfs \
   /mnt/cephfs
sudo systemctl enable docker
sudo systemctl start docker
sudo docker swarm join \
   --token SWMTKN-1-18i1a648o48cds5zuz7xoc3vafj30mju3fa2et2glkg6ili0b5-7geklp8j449yx5fkrdsq7vjum 10.50.0.44:2377
sudo sleep 60
sudo docker service create \
  --network gs_stack_default \
  --constraint node.hostname==`uname -n` \
 --log-driver json-file --log-opt max-size=10m \
  --env CLUSTER_CONFIG_DIR=/opt/geoserver/data_dir/cluster/slave1 \
  --env instanceName=`uname -n|cut -d '.' -f 1` \
  --env GEOSERVER_LOG_LOCATION=/opt/geoserver/logs/geoserver.log \
  --env COOKIE="JSESSIONID prefix" \
  --env GWC_DISKQUOTA_DISABLED="true" \
  --env GWC_METASTORE_DISABLED="true" \
  --env POSTGRES_ADDR=10.50.4.182 \
  --env POSTGRES_PORT=5432 \
  --env DBNAME=wfas \
  --env PROXY_NAME="wfas-load-balancer-236055462.us-west-2.elb.amazonaws.com" \
  --env PROXY_HTTPS_PORT=443 \
  --publish mode=host,target=8080,published=8081 \
  --mount type=bind,source=/mnt/cephfs/geoserver/data_dir,target=/opt/geoserver/data_dir \
  --mount type=bind,source=/mnt/cephfs,target=/mnt/cephfs \
  --name geoserver-`uname -n|cut -d '.' -f 1` \
  wfas/wfas-repo:geoserver-2.18.5-alpine
```
#### Acions upon termination:

5. Remove docker service
6. Demote node on docker swarm
7. Leave docker swarm
8. Detach EBS volume. 
9. Remove instance from load balancer? 

#### Step 2. Create a document using the Amazon Systems Manager console (under Shared Resources->Documents): 

     act-on-terminate-document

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
          "sudo echo 'running act-on-terminate-document for instance ' ${INSTANCE} ' on ' `date` >>/mnt/cephfs/tmp/act-on-terminate.log",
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
#### Step 3. Create IAM roles:

```
aws iam get-role --role-name apetkov_SNSRoleForAutoScaling
{
    "Role": {
        "Description": "Allows EC2 Auto Scaling to publish to SNS and SQS notification targets in your account.", 
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17", 
            "Statement": [
                {
                    "Action": "sts:AssumeRole", 
                    "Effect": "Allow", 
                    "Principal": {
                        "Service": "autoscaling.amazonaws.com"
                    }
                }
            ]
        }, 
        "MaxSessionDuration": 3600, 
        "RoleId": "AROA54LLJTGNXV2NPEWTN", 
        "CreateDate": "2022-12-09T14:32:49Z", 
        "RoleName": "apetkov_SNSRoleForAutoScaling", 
        "Path": "/", 
        "RoleLastUsed": {
            "Region": "us-west-2", 
            "LastUsedDate": "2022-12-12T08:50:44Z"
        }, 
        "Arn": "arn:aws:iam::954244635035:role/apetkov_SNSRoleForAutoScaling"
    }
}

aws iam list-attached-role-policies --role-name apetkov_SNSRoleForAutoScaling
{
    "AttachedPolicies": [
        {
            "PolicyName": "AutoScalingNotificationAccessRole", 
            "PolicyArn": "arn:aws:iam::aws:policy/service-role/AutoScalingNotificationAccessRole"
        }
    ]
}

```
#### Step 4. Create an SNS Topic (WFASInstanceTerminationTopic)
--topic arn:aws:sns:us-west-2:954244635035:WFASInstanceTerminationTopic

**TODO:** How to delete subscriptions? Update: Edit subscriptions by going to Amazon SNS console and then choose the Subscriptions link.

#### Step 5. Create an autoscale group (owf-wfas-geoserver-autoscale-group) in EC2 Console->AutoScaling Groups
 1. Group details--define a name, and desired/min/max capacity
 2. Launch Template--select the launch template defined above
 3. Load Balancing--select the  geoserver-instances target group
 4. Tags (key:value, tag new instances set to 'yes'):
```
    Environment: DEV
    Name: owf-wfas-geoserver-autoscale-group-worker-node 
    Project: WeatherStream
```
 5. Automatic scaling: 2 Simple scaling up and down policies with CPU Util >=90 and <=10 conditions
 6. Create a lifecycle hook **owf-act-on-terminate-document** (Instance Management:Lifecycle Hooks), with autoscaling:EC2_INSTANCE_TERMINATING Lifecycle transition, Default result CONTINUE, and 600 sec Heartbeat timeout. I also registered the SNS Topic to this lifecycle hook, using aws cli:

```
aws autoscaling put-lifecycle-hook \
     --lifecycle-hook-name owf-act-on-terminate-document \
     --auto-scaling-group-name owf-wfas-geoserver-autoscale-group \
     --lifecycle-transition autoscaling:EC2_INSTANCE_TERMINATING \
     --notification-target-arn arn:aws:sns:us-west-2:954244635035:WFASInstanceTerminationTopic \
     --role-arn arn:aws:iam::954244635035:role/apetkov_SNSRoleForAutoScaling
```  


Tutorials on running commands upon termination:

* [Using Auto Scaling lifecycle hooks, Lambda, and EC2 Run Command](https://github.com/aws-samples/aws-lambda-lifecycle-hooks-function)
* [Run code before terminating an EC2 Auto Scaling instance](https://aws.amazon.com/blogs/infrastructure-and-automation/run-code-before-terminating-an-ec2-auto-scaling-instance/)
* [Amazon EC2 Auto Scaling lifecycle hooks...](https://blog.fourninecloud.com/auto-scaling-lifecycle-hooks-to-export-server-logs-when-instance-terminating-58e06d7c0d6a)

Steps taken, following the [last guide](https://blog.fourninecloud.com/auto-scaling-lifecycle-hooks-to-export-server-logs-when-instance-terminating-58e06d7c0d6a) in the list above:
2. Create IAM roles for instance and lambda function.


--create/edit the lifecycle hook in the autoscale group: act-on-terminate

--create a Cloudwatch Event Rule, and define a SSM Run Command target: WFASExecuteOnTerminateRule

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

- [x] Remove EFS volume.

- [x] Build alpine-based Geoserver Docker container.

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

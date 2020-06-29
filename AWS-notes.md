## Summary
This page will contain notes specific to deploying a Geoserver docker-based cluster on Amazon Web Services (AWS). 

## Storage options: EBS vs EFS

### Optimizing EFS performance:
https://docs.aws.amazon.com/efs/latest/ug/performance.html
There are two modes for EFS: **general purpose** vs **throughput optimized**.

## Configure sticky sessions for your Classic Load Balancer

https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-sticky-sessions.html
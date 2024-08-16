The Faas Message Interface(FMI) uses the [TCPunch](https://github.com/spcl/TCPunch) 
communication library and Rendezvous server to establish socket
communication between two AWS Lambda functions.  In order to run FMI Python
scripts, it is necessary to deploy a Rendezvous Server on the public internet.

The UVA DS5110 AWS account has includes a prebuilt Docker image
that can be used.  The following steps outline usage:

1) Navigate to the AWS Elastic Container Service (ECS) via the AWS Console

![](images/ecs1.png)

2) Select the rendezvous-tcpunch-fargate-task from the list and select rendezvous-tcpunch-fargate-task:1
3) Select the Deploy option, Select the fargate1 cluster and select the launch type as FARGATE.
4) Scroll down to the Networking section and choose the open access security group as the only security group associated with this task.

![](images/ecs2.png)

5) Select Create at the bottom of the page
6) After the Rendezvous server starts, you will need to extract the public ip address from the task.  We will use that as the IP address for the A Route 53 record.
7) Navigate to the AWS Route 53 service, select the uva-ds5110.com hosted zone, and update the rendezvous.uva-ds5110.com record with the IP Address retrieved from the previous step. 

8) ![](images/route53.png)

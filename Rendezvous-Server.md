The Faas Message Interface(FMI) uses the [TCPunch](https://github.com/spcl/TCPunch) 
communication library and Rendezvous server to establish socket
communication between two AWS Lambda functions.  In order to run FMI Python
scripts, it is necessary to deploy a Rendezvous Server on the public internet.

The UVA DS5110 AWS account has includes a prebuilt Docker image
that can be used.  The following steps outline usage:

1) Navigate to the AWS Elastic Container Service (ECS) via the AWS Console
   ![](images/ecs1.png)
2) Next, select the rendezvous-tcpunch-fargate-task from the list and select rendezvous-tcpunch-fargate-task:1
3) 


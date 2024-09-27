An AWS Step function has been developed to facilate orchestration of FaaS Message Inteface (FMI) lambda functions.  Step functions are represented 
as state machines and tasks.  For the DS5110 class, the MyStateMachine-e5ydt2afc state machine 
has been created.  This step function takes an input payload and generates appropriate 
AWS Lambda fmi_executor payloads.  The format of the input payload is:

```json
{
  "world_size": "2",
  "bucket": "fmi-lambda-demo",
  "script": "scripts/fmi-test.py"
}
```

In this payload we use *world_size* to represent 
the number of lambda functions to invoke, *bucket* 
to represent the S3 bucket that contains the fmi 
python script, and *script* to represent the path 
on the S3 bucket where the script can be found.

To edit the input payload:
1) Navigate to the AWS Step Function service
2) Select the MyStateMachine-e5ydt2afc state machine
3) Select edit to edit the state machine
4) Select the Lambda init state
5) On the right, scroll to the payload section

![](images/statemachine1.png)

It is suggested that students replicate both the state 
machine and the fmi_init AWS Lambda Function for 
experiments or class projects.

To execute the state machine, Select the Execute button.

A video explaining this process can be found [here](https://fmi-lambda-demo.s3.amazonaws.com/videos/video1529911804.mp4).

Each student will receive a step function assignment from the Professor of the course.  Make sure you use the assigned step function for your lab.

To get started complete the following:
1) Create an S3 bucket that will host your python script
2) Create a folder structure within your S3 bucket
3) Upload a python script to the created folder
4) Execute the step function and validate results in the following log group: /aws/lambda/fmi_executor
5) Remember to log something that uniquely identifies your execution in the python script.  This will help you locate your execution.
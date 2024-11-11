An AWS Step function has been developed to facilate orchestration of AI For Astronomy Serverless Inference.  Step functions are represented 
as state machines and tasks.  For the DS5110 class, the cosmicai state machine 
has been created.  This step function takes an input payload and generates appropriate 
AWS Lambda fmi_executor payloads.  The format of the input payload is:

```json
{
  "bucket": "cosmicai2",
  "world_size": "2",
  "object_type": "folder",
  "S3_object_name": "scripts/Anomaly Detection",
  "data_path": "/tmp/scripts/Anomaly Detection/Inference/resized_inference.pt",
  "script": "/tmp/scripts/Anomaly Detection/Inference/inference.py"
}
```

In this payload we use *world_size* to represent 
the number of lambda functions to invoke, *bucket* 
to represent the S3 bucket that contains the fmi 
python script, *S3_object_name* to represent the path 
on the S3 bucket where the script can be found, *data_path* to represent where the resized_inference.pt can be founder, and *script* to represent the inference script.

To edit the input payload:
1) Navigate to the AWS Step Function service
2) Select the cosmicai state machine
3) Select edit to edit the state machine
4) Select the Lambda init state
5) On the right, scroll to the payload section

![](images/statemachine2.png)

It is suggested that students replicate both the state 
machine and the cosmic-init AWS Lambda Function for 
experiments or class projects.

To execute the state machine, Select the Execute button.

To get started complete the following:
1) Create an S3 bucket that will host your python script
2) Create result and scripts folders in this S3 Bucket
3) Clone the following repository: https://github.com/mstaylor/AI-for-Astronomy.git (i.e., git clone https://github.com/mstaylor/AI-for-Astronomy.git)
4) Copy the Anomaly Detection folder located under code to the S3 bucket.  
5Execute the step function
6) You can view the execution logs by navigating to the following Cloudwatch Log Group: /aws/lambda/cosmic-executor
7) Results of the collective reduce operation are post to the S3 Bucket's result folder under 0 (rank zero)

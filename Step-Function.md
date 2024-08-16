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
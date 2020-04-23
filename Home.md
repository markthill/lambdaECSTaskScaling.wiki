### Architecture Diagram

![Alt](images/ecsLambdaScaling.png)

### ECS Lambda Scaling - Resources Required

1. Utilize the Serverless Framework to deploy the necessary resources to scale Services that register correctly
    1. Three Lambda Functions
        1. scale_out
            1. responsible for scaling out a service when an alarm is triggered
            1. also sets the corresponding scale-out-rule which will reset the scale-out-alarm after the cooldown
        1. scale_in
            1. responsible for scaling in a service when an alarm is triggered
            1. also sets the corresponding scale-in-rule which will reset the scale-in-alarm after the cooldown
        1. reset_alarm
            1. The reset_alarm function is responsible for resetting the status of the alarm to OK after the cooldown
    1. DynamoDb Table
        1. ScaledServices table - this is responsible for holding the information about the scaling of the services
            1. The cooldown is stored here
            1. The step adjustments are stored here
    1. SNS Topics
        1. scale-in-topic - Any alarm triggering scale in sends a message to this topic which is registered with the scale_in Lambda function
        1. scale-out-topic - Any alarm triggering scale out sends a message to this topic which is registered with the scale_out Lambda function

### Deployment of the ECS Lambda Scaling service

This project utilizes [The Serverless Framework](https://serverless.com/) to deploy the necessary resources to implement the
deployment.  Follow the instructions to [install](https://serverless.com/framework/docs/getting-started/) the framework.  Then
it is as simple as running `sls deploy` to deploy the resources.  You must have established aws credentials with the proper
permissions/policies enabled.

1. Install the Serverless Framework
1. Establish AWS credentials to your account
1. Deploy the lambdaecstaskscaling service (This deploys the above resources)
    ```
    $ sls deploy
    ```
   
### Why do we need additional resources?

The service requiring scaling will require a few extra resources to scale (two rules).  The basic AWS alarm will not reset itself
when it goes into the alarm state, so it has to be reset manually.  Explanation...  If you have an ECS Service that has
an alarm monitoring CpuUtilization and the alarm triggers on a 60% Threshold the alarm will go into "ALARM" state when
it goes above 60%.  But let's say that it goes to 200% and you scale your service up which only brings the CpuUtilization
down to 80% and it stays there.  You actually want the service to scale again after your cooldown period if it stays 
there, but because the CpuUtilization never drops down below the 60% Threshold the Alarm monitoring it never gets
reset and therefore it never triggers the alarm again.  Autoscaling alarms work differently and have a built-in
cooldown and will continue to trigger, but the normal alarms will not continuously trigger unless the dimension
being monitored drops below the threshold and resets the alarm.

### Deploy your service
 
1. The suggetion would be to create a CloudFormation stack to contain your resources
    1. An [example](https://github.com/markthill/lambdaECSTaskScaling/blob/master/tmp/exampleServiceCloudFormation.json) of a CloudFormation stack can be found here.
    1. The contents should be:
        1. Your AWS:ECS:Service
        1. Your two alarms (AWS::CloudWatch::Alarm) which monitor your service.
            1. Alarm which triggers scaling out
                1. The alarm action must feed the SNS scale out topic from the ECS scaling service (there is an ouput in that stack)
            1. Alarm which triggers scaling in
                1. The alarm action must feed the SNS scale in topic from the ECS scaling service (there is an ouput in that stack)
        1. Your two rules (AWS::Events::Rule) which are responsible for resetting your alarms.
            1. Rule which resets the scaling out alarm
                1. The target of this rule must be the arn of your Lambda reset_alarm function
                1. The scheduled expression should be a bogus historic cron as it will be reset when necessary
            1. Rule which resets the scaling in alarm
                1. The target of this rule must be the arn of your Lambda reset_alarm function
                1. The scheduled expression should be a bogus historic cron as it will be reset when necessary
1. Register your service in the DynamoDb table by creating two items in the ScalingServices table
    1. The item for scaling in
        1. Here is an [example](https://github.com/markthill/lambdaECSTaskScaling/blob/master/tmp/sample-dynamodb-scale-in-item.json) or below is the json.
        This follows [Application Autoscaling Step Scaling Policies](https://docs.aws.amazon.com/autoscaling/application/userguide/application-auto-scaling-step-scaling-policies.html)
        pretty closely, but not exactly (I left AdjustmentType and MetricAggregationType which aren't used but will be there if we switch back to application autoscaling).
        
        ```json
        {
          "AdjustmentType": "ChangeInCapacity",
          "Cooldown": 5,
          "MetricAggregationType": "Average",
          "MinimumServiceCount": 1,
          "ServiceId": "ecs-scaling-web-nginx-in",
          "StepAdjustments": [
            {
              "MetricIntervalLowerBound": -10,
              "MetricIntervalUpperBound": 0,
              "ScalingAdjustment": -1
            },
            {
              "MetricIntervalLowerBound": -20,
              "MetricIntervalUpperBound": -10,
              "ScalingAdjustment": -2
            },
            {
              "MetricIntervalUpperBound": -20,
              "ScalingAdjustment": -3
            }
          ]
        }
        ```
        
        1. The ServiceId must match the $CLUSTER_NAME-$SERVICE_NAME-in.  If you use example CF Stack above you would find the values in the AWS::ECS::Service
        1. Using the example above the ServiceId would be 'ecs-cluster-web-nginx-in'
    1. The item for scaling out
        1. Here is an [example](https://github.com/markthill/lambdaECSTaskScaling/blob/master/tmp/sample-dynamodb-scale-out-item.json) or below is the json
        
            ```json
            {
              "AdjustmentType": "ChangeInCapacity",
              "Cooldown": 5,
              "MaximumServiceCount": 4,
              "MetricAggregationType": "Average",
              "ServiceId": "ecs-scaling-web-nginx-out",
              "StepAdjustments": [
                {
                  "MetricIntervalLowerBound": 0,
                  "MetricIntervalUpperBound": 15,
                  "ScalingAdjustment": 1
                },
                {
                  "MetricIntervalLowerBound": 15,
                  "MetricIntervalUpperBound": 25,
                  "ScalingAdjustment": 2
                },
                {
                  "MetricIntervalLowerBound": 25,
                  "ScalingAdjustment": 3
                }
              ]
            }
            ```
        
        1. The ServiceId must match the $CLUSTER_NAME-$SERVICE_NAME-out.  If you use the example CF stack above you would find the values in the AWS::ECS::Service
        1. Using the example above the ServiceId would be 'ecs-cluster-web-nginx-out'

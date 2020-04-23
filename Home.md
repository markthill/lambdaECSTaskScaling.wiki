### Architecture Diagram

![Alt](images/ecsLambdaScaling.png)

### Resources Required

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

### Deployment

1. Deploy the lambdaecstaskscaling service (This deploys the above resources)
1. Create an ECS service that registers with the lambdaecstaskscaling service
1. An [example](https://github.com/markthill/lambdaECSTaskScaling/blob/master/tmp/exampleServiceCloudFormation.json) of a CloudFormation stack can be found here.
1. Register your service in the DynamoDb table by creating two items
    1. The service scaling out
    1. The service properties for scaling in
        1. Here is an [example](https://github.com/markthill/lambdaECSTaskScaling/blob/master/tmp/sample-dynamodb-scale-in-item.json)
        1. The ServiceId must match the $CLUSTER_NAME-$SERVICE_NAME-in.  If you use the following example above you would find the values in the AWS::ECS::Service
        1. Using the example above the ServiceId would be 'ecs-cluster-web-nginx-in'
    1. The service properties for scaling in
        1. Here is an [example](https://github.com/markthill/lambdaECSTaskScaling/blob/master/tmp/sample-dynamodb-scale-out-item.json)
        1. The ServiceId must match the $CLUSTER_NAME-$SERVICE_NAME-out.  If you use the following example above you would find the values in the AWS::ECS::Service
        1. Using the example above the ServiceId would be 'ecs-cluster-web-nginx-out'

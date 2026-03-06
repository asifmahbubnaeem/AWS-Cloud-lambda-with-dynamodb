<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Fetch Data with AWS Lambda

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-lambda)

**Author:** asif naeem  
**Email:** asifnaim0123@gmail.com

---

## Fetch Data with AWS Lambda

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_p9thryj2)

---

## Introducing Today's Project!

In this project, I will demonstrate how to create a Dynamodb database table and retrive data using lambda function.

### Tools and concepts

Services I used were lamda & DynamoDb. Key concepts I learnt include Lambda functions read only policy and inline policy that allows to read the data from db.

### Project reflection

This project took me approximately 60 minutes.

I chose to do this project today because I wanted to have handson experience working with lambda & dynamodb service.

---

## Project Setup

To set up my project, I created a database using Dynamodb. The partition key is the heart of how dynamodb organizes data, which means this is way how data spreads out accross the servers.

In my DynamoDB table, I added three attributes.  DynamoDB is schemaless, which means we can add attribute as we need.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_a112c3d5)

### AWS Lambda

AWS Lambda is a service that helps run code without a server. I'm using Lambda in this project to retrive user data from dynamoDB.

---

## AWS Lambda Function

My Lambda function has an execution role, which is the limiting factor of doing the specific task only having limited access to the required AWS other services. By default, the role grants only wrriting logs to cloudwatch.

My Lambda function will take the userId as input and will retrive data relavant to the userId from the DB. It uses AWS SDK for javascript to interact with DynamoDB.

The code uses AWS SDK, which is a software development kit. My code uses SDK to interact with Dynamodb.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_a1b2c3d5)

---

## Function Testing

To test whether my Lambda function works, I have done some testing. The test is written in json format. If the test is successful, I'd see AccessDeniedException.

The test displayed a 'success' because function could work perfectly but the function's response was actually blocked because the lambda service does not have the access permission to dynamodb.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_u1v2w3x4)

---

## Function Permissions

To resolve the AccessDenied error we need to attach policy to give access to Dynamodb for the lambda service.

There were four DynamoDB permission policies I could choose from, but I didn't pick none of those had GetItem property.

AmazonDynamoDBReadOnlyAccess was the right choice because it has GetItem in the policy.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_3ethryj2)

---

## Final Testing and Reflection

To validate my new permission settings, I have given read access permission to dynamodb. The results were successful.

Web apps are a popular use case of using Lambda and DynamoDB. For example, I could retrive product details, order, retrive all contents of a social media based on profile, fetch blogs as welll

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_p9thryj2)

---

## Enahancing Security

For my project extension, I challenged myself to provide Lamda functions permission policy more secure and granular giving more control on the policy.

To create the permission policy, I used JSON option because it was easier.

When updating a Lambda funciton's permission policies, you could risk of loosing access to the db. I validated that my Lambda function still works by retesting the lambda function.

![Image](http://learn.nextwork.org/delighted_chartreuse_swift_buddha's_hand_citron/uploads/aws-compute-lambda_1qthryj2)

---

---

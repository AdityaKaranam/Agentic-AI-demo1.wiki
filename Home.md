Welcome to the Agentic-AI-demo1 wiki!


Here’s a practical example of how you can implement an **AWS access key generation workflow with approval** using Amazon Bedrock Agents, AWS Step Functions, Lambda, and Amazon SES:

---

## Use Case: AWS Access Key Request with Approval Workflow

**Scenario:**  
A user asks the Bedrock Agent to generate a new AWS access key. The agent initiates a workflow that sends an approval email to an authorized approver. Only after approval is the new access key generated and provided to the user.

---

## Workflow Steps

1. **User Requests New Access Key**
   - *User interaction:* “Please generate a new AWS access key for me.”
   - *Agent action:* The Bedrock Agent processes the request and triggers an AWS Step Functions workflow.

2. **Workflow Initiates Approval**
   - *Step Functions:* The workflow calls a Lambda function to send an approval request email via Amazon SES to the designated approver[1][2].
   - *Lambda function:* Prepares the email with an approval link and sends it to the approver.

3. **Approver Reviews and Approves**
   - *Approver action:* The approver clicks the approval link in the email.
   - *Lambda/API Gateway:* The link triggers a Lambda function (via API Gateway) that records the approval in DynamoDB[1][2].

4. **Check for Approval**
   - *Step Functions:* The workflow checks DynamoDB for the approval status.
   - *If approved:* Proceeds to generate the new access key.
   - *If not approved/rejected:* Notifies the user of rejection.

5. **Generate and Return New Access Key**
   - *Lambda function:* Uses the AWS SDK (boto3) to generate a new access key for the user.
   - *Agent response:* The Bedrock Agent informs the user that their new access key is ready and provides the details securely.

---

## Architecture Overview

| Component           | Role                                                                 |
|---------------------|----------------------------------------------------------------------|
| Amazon Bedrock      | Conversational AI, processes user request, orchestrates workflow     |
| AWS Step Functions  | Workflow orchestration, manages approval and key generation steps    |
| AWS Lambda          | Sends approval emails, checks approval status, generates access keys |
| Amazon SES          | Sends approval and notification emails                               |
| DynamoDB            | Stores request and approval status                                   |
| API Gateway         | Receives approval callback via web link                              |

---

## Sample Flow

1. **User:** “Please generate a new AWS access key for me.”
2. **Bedrock Agent:** “I’ll initiate a request. An approver will review it shortly.”
3. **Lambda:** Sends approval email to approver.
4. **Approver:** Clicks approval link in email.
5. **Lambda:** Updates DynamoDB with approval.
6. **Step Functions:** Checks DynamoDB, proceeds with key generation.
7. **Lambda:** Generates new access key.
8. **Bedrock Agent:** “Your new AWS access key has been generated. Please check your secure inbox for details.”

---

## Why This Is Minimal Budget

- **Serverless:** Uses Bedrock, Step Functions, Lambda, SES, and DynamoDB—pay only for what you use.
- **No custom infrastructure:** No servers to manage.
- **Scalable:** Can handle multiple requests and approvers with minimal incremental cost.

---

This workflow ensures secure, auditable, and compliant access key generation with built-in approval, all orchestrated by your Bedrock Agent and AWS serverless services[1][2][3].

Sources
[1] Implement manual approval confirmation email from 2 people https://repost.aws/questions/QU6_9Js7I5QIy81QiNUx4lWw/implement-manual-approval-confirmation-email-from-2-people
[2] Using callback URLs for approval emails with AWS Step Functions https://aws.amazon.com/blogs/aws/using-callback-urls-for-approval-emails-with-aws-step-functions/
[3] Implementing Serverless Manual Approval Steps in ... - AWS https://aws.amazon.com/blogs/compute/implementing-serverless-manual-approval-steps-in-aws-step-functions-and-amazon-api-gateway/
[4] Amazon Bedrock: Authenticate action https://docs.automationanywhere.com/bundle/enterprise-v2019/page/bedrock-authenticate-action.html
[5] AWS Step Functions Workflow: Automating Access Management https://www.linkedin.com/pulse/aws-step-functions-workflow-automating-access-management-alvis-cheng-kqy0e
[6] Identity and access management for Amazon Bedrock https://docs.aws.amazon.com/bedrock/latest/userguide/security-iam.html
[7] Amazon Bedrock - Generative AI - AWS https://aws.amazon.com/bedrock/
[8] Getting started with Amazon Bedrock - AWS Documentation https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html
[9] Access Amazon Bedrock foundation models - AWS Documentation https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html
[10] Lambda function examples - Amazon Simple Email Service https://docs.aws.amazon.com/ses/latest/dg/receiving-email-action-lambda-example-functions.html
[11] api-lambda-send-email-ses - AWS Serverless Application Repository https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:375983427419:applications~api-lambda-send-email-ses
[12] Manual Approval in AWS CodePipeline with Lambda and SNS https://supportsages.com/blog/Manual-Approval-in-AWS-CodePipeline-with-Lambda-and-SNS
[13] Best practices for handling email messages within a flow - AWS https://aws.amazon.com/blogs/contact-center/best-practices-for-handling-email-messages-within-a-flow/
[14] Automating tasks using Amazon Bedrock Agents and AI https://blog.serverlessadvocate.com/automating-tasks-using-amazon-bedrock-agents-and-ai-4b6fb8856589
[15] Create a service role for Amazon Bedrock Knowledge Bases https://docs.aws.amazon.com/bedrock/latest/userguide/kb-permissions.html
[16] Amazon Bedrock Agents: Unlocking New Possibilities in Generative AI https://www.stormit.cloud/blog/amazon-bedrock-agents/
[17] How do I use Lambda and Amazon SES to send email? - AWS re:Post https://repost.aws/knowledge-center/lambda-send-email-ses
[18] Add a manual approval action to a stage - AWS CodePipeline https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html




Additional feature
in the context of IAM roles give me 25 best practices, I want to use this as a source for my use case where I will have a user reach out to an Amazon Bedrock Agent for requested involving IAM permissions and use this best practices as a RAG
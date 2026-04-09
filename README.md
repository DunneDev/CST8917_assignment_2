# Assignment 2 – Serverless Service Alternatives Report

## Azure Functions

| Feature | Azure Functions | AWS Equivalent | GCP Equivalent |
| --------------- | --------------- | --------------- | --------------- |
|Overview| Event-driven serverless compute platform that runs code in response to triggers.|  AWS Lambda |Cloud Functions|
|Core Features |Supports triggers (HTTP, Timer, Queue, Blob), input/output bindings, multiple languages.| Lambda triggers (API Gateway, S3, DynamoDB, EventBridge), supports multiple languages.| Cloud Functions triggers (HTTP, Pub/Sub, Cloud Storage), supports multiple languages.|
|Integration Options| Deep integration with Azure services (Logic Apps, Event Grid, Service Bus, Cosmos DB).| Works with AWS ecosystem (S3, DynamoDB, SNS, SQS, Step Functions).| Integrates with GCP services (Pub/Sub, Firestore, Storage, Scheduler).|
|Monitoring & Observability| Azure Monitor, Application Insights, logs in portal.| CloudWatch Logs, X-Ray tracing.| Cloud Logging, Cloud Monitoring, Error Reporting.|
|Pricing Model |Pay-per-execution with GB-seconds & execution count.| Pay-per-execution with duration and memory.| Pay-per-execution with memory & CPU time.|
|Strengths & Weaknesses| Highly flexible bindings simplify integrations; Azure-specific knowledge required.| Highly mature, broad integration, less native binding support.| Simple for event-driven tasks; fewer built-in binding options.|

Azure Functions excels with bindings that reduce boilerplate for connecting to other services. AWS Lambda has broader language support and mature ecosystem but requires more manual wiring for service integrations. GCP Cloud Functions is lightweight and easy to deploy but lacks the rich binding system of Azure.

<https://learn.microsoft.com/en-us/azure/azure-functions/>

<https://aws.amazon.com/documentation-overview/lambda/>

<https://docs.cloud.google.com/functions/docs>

## Durable Functions

| Feature | Azure Functions | AWS Equivalent | GCP Equivalent |
| --------------- | --------------- | --------------- | --------------- |
|Overview| Extension of Azure Functions for stateful workflows, orchestration, fan-out/fan-in patterns.| AWS Step Functions |Workflows|
|Core Features |Orchestrations, chaining, retries, parallel execution, timers.| State machines, parallel tasks, error handling, retries. |Sequential & parallel steps, error handling, integration with GCP services.|
|Integration Options |Integrates with Functions, Logic Apps, Event Grid.| Integrates with Lambda, S3, DynamoDB, SNS/SQS.| Integrates with Cloud Functions, Pub/Sub, Cloud Storage.|
|Monitoring & Observability| Azure Monitor, Application Insights, visual orchestration tracing.| CloudWatch, Step Functions console visualizations. |Logging and execution tracking in Workflows UI.|
|Pricing Model| Charged for function execution and storage for state. |Step Functions: charged per state transition; Lambda execution cost applies. |Pay per workflow execution and Cloud Function invocations.|
| Strengths & Weaknesses| Simplifies complex orchestrations; tight Azure integration. |Mature, robust for enterprise; more verbose to define state machines. |Lightweight orchestration; less feature-rich than Step Functions or Durable Functions.|

Durable Functions allow complex workflows to be orchestrated using code rather than configuration. AWS Step Functions provide a visual state machine and strong enterprise adoption. GCP Workflows is simpler but lacks native code-based orchestration features.

<https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions/durable-functions-overview>

<https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html>

<https://docs.cloud.google.com/workflows/docs>

## Logic Apps

| Feature | Azure Logic Apps | AWS Equivalent | GCP Equivalent |
|---|---|---|---|
| Overview | Low-code, event-driven workflow automation platform. | AWS Step Functions / Amazon EventBridge Scheduler | Google Cloud Workflows |
| Core Features | Hundreds of connectors, visual designer, triggers, actions, conditions. | Step Functions: visual state machine, EventBridge Scheduler: event-driven workflows. | Sequential workflows, integrations with GCP APIs. |
| Integration Options | Native connectors for Microsoft 365, Salesforce, Dynamics, Storage, Service Bus. | AWS ecosystem, custom Lambda integrations. | GCP services, HTTP endpoints. |
| Monitoring & Observability | Azure Monitor, run history logs. | CloudWatch, Step Functions execution history. | Cloud Logging, Workflows UI. |
| Pricing Model | Pay-per-action & trigger; connector tiers. | Step Functions per state transition; EventBridge per event. | Workflow execution count & Cloud Function invocations. |
| Strengths & Weaknesses | Easy for business logic automation; Azure-centric. | Enterprise-grade, broad AWS ecosystem support; more complex setup. | Lightweight, simpler integrations; fewer prebuilt connectors. |

Logic Apps focus on business logic and low-code automation. AWS Step Functions can achieve similar orchestration but may need Lambda for actions. GCP Workflows is simpler, suitable for developers comfortable with code-based workflows.

<https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-overview>

<https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html>

<https://docs.cloud.google.com/workflows/docs>

## Azure Service Bus

| Feature | Azure Service Bus | AWS Equivalent | GCP Equivalent |
|---|---|---|---|
| Overview | Fully managed message broker for enterprise messaging. | Amazon SQS & SNS | Pub/Sub |
| Core Features | Queues, Topics/Subscriptions, FIFO, dead-letter queues. | SQS: message queues; SNS: pub/sub; FIFO supported. | Pub/Sub: publish/subscribe messaging, at-least-once delivery. |
| Integration Options | Works with Functions, Logic Apps, Event Grid, .NET SDK. | Lambda triggers, EC2, S3, EventBridge. | Cloud Functions, App Engine, Dataflow. |
| Monitoring & Observability | Azure Monitor, metrics, diagnostic logs. | CloudWatch metrics/logs. | Cloud Monitoring & Logging. |
| Pricing Model | Pay per message & message size, basic/standard/premium tiers. | SQS/SNS: per request & payload size. | Pub/Sub: per message and data volume. |
| Strengths & Weaknesses | Rich features, enterprise-ready; tighter Azure integration. | Mature, reliable; SQS+SNS split can be confusing. | Simpler, serverless-friendly; fewer advanced messaging features. |

Azure Service Bus provides enterprise-grade messaging with advanced features
like topics, sessions, and transactions for reliable and complex communication
patterns. Amazon SQS / Amazon SNS offer scalable but separate queueing and
pub/sub services, requiring more architectural composition to match Service Bus
capabilities. Google Cloud Pub/Sub delivers a unified, fully managed messaging
system that prioritizes simplicity and scalability over advanced enterprise
features.

<https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview>

<https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html>

<https://docs.cloud.google.com/pubsub/docs>

## Azure Event Grid

| Feature | Azure Event Grid | AWS Equivalent | GCP Equivalent |
|---|---|---|---|
| Overview | Event routing service for reactive architectures. | Amazon EventBridge | Cloud Pub/Sub / Eventarc |
| Core Features | Event routing, filtering, schema support, fan-out. | Event routing, filtering, schema validation, integration with AWS services. | Event routing, filtering, integrations with GCP services. |
| Integration Options | Functions, Logic Apps, Service Bus, custom webhooks. | Lambda, Step Functions, SNS, SQS. | Cloud Functions, Workflows, App Engine. |
| Monitoring & Observability | Azure Monitor, diagnostic logs. | CloudWatch metrics, logs. | Cloud Logging, monitoring dashboards. |
| Pricing Model | Pay per operation/event published. | Pay per event published/ingested. | Pay per event delivery & volume. |
| Strengths & Weaknesses | Highly scalable, easy fan-out; Azure-specific. | Enterprise-ready, robust AWS ecosystem; more complex setup. | Simple, serverless-friendly; fewer advanced routing features. |

Azure Event Grid enables low-latency, push-based event routing with seamless
integration across Azure services. Amazon EventBridge provides a highly
flexible and feature-rich event bus with advanced filtering and strong SaaS
integration support. Google Cloud Eventarc offers a simple, GCP-native event
routing solution that is still evolving compared to its Azure and AWS
counterparts.

<https://learn.microsoft.com/en-us/azure/event-grid/overview>

<https://aws.amazon.com/documentation-overview/eventbridge/>

<https://docs.cloud.google.com/eventarc/docs>

## Azure Event Hubs

| Feature | Azure Event Hubs | AWS Equivalent | GCP Equivalent |
|---|---|---|---|
| Overview | Big data streaming platform and event ingestion service. | Amazon Kinesis Data Streams | Pub/Sub |
| Core Features | High-throughput ingestion, partitions, capture, consumer groups. | Real-time data streaming, shards, enhanced fan-out. | Message ingestion, high-throughput Pub/Sub, subscription support. |
| Integration Options | Functions, Stream Analytics, Data Lake, Power BI. | Lambda, Firehose, S3, Redshift, analytics services. | Cloud Functions, Dataflow, BigQuery. |
| Monitoring & Observability | Metrics in Azure Monitor, diagnostic logs. | CloudWatch metrics/logs, Kinesis Data Analytics. | Cloud Monitoring & Logging, metrics in Pub/Sub console. |
| Pricing Model | Pay per throughput unit & retention. | Pay per shard-hour & PUT payloads. | Pay per message volume and egress. |
| Strengths & Weaknesses | Enterprise-grade streaming, rich tooling; Azure-specific. | Mature, real-time streaming, highly scalable; more complex setup. | Serverless-friendly; simpler than Event Hubs/Kinesis for large-scale streaming. |

Azure Event Hubs is a high-throughput event streaming service optimized for
real-time data ingestion and analytics workloads. Amazon Kinesis Data Streams
provides powerful and scalable streaming with fine-grained control, though it
requires more manual configuration. Google Cloud Pub/Sub delivers a fully
managed, serverless streaming and messaging service that emphasizes ease of use
and automatic scaling.

<https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about>

<https://docs.aws.amazon.com/streams/latest/dev/introduction.html>

<https://docs.cloud.google.com/pubsub/docs>


## Amazon CloudWatch Metrics
* CloudWatch provides metrics for every services in AWS
* Metric is a variable to monitor (CPUUtilization, NetworkIn…)
* Metrics belong to namespaces
* Dimension is an attribute of a metric (instance id, environment, etc…).
* Up to 30 dimensions per metric
* Metrics have timestamps
* Can create CloudWatch dashboards of metrics
* Can create CloudWatch Custom Metrics (for the RAM for example)

## Cloud watch metric streams

* Continually stream CloudWatch metrics to a destination of your choice, with near-real-time delivery and low latency.

          1. Amazon Kinesis Data Firehose (and then its destinations)
          1. 3rd party service provider: Datadog, Dynatrace, New Relic, Splunk, Sumo Logic…

* Option to filter metrics to only stream a subset of them

![image](https://github.com/udaykumar129/AWS/assets/94217899/5f9eefd3-e2d1-4d5b-8b29-d2e40286bbc2)


## Cloud watch logs

* Log groups: arbitrary name, usually representing an application
* Log stream: instances within application / log files / containers
* Can define log expiration policies (never expire, 1 day to 10 years…)
* CloudWatch Logs can send logs to:
     1. Amazon S3 (exports)
     1. Kinesis Data Streams
     1. Kinesis Data Firehose
     1. AWS Lambda
     1. OpenSearch
* Logs are encrypted by default
* Can setup KMS-based encryption with your own keys


## Cloud watch logs - Sources

*  SDK, CloudWatch Logs Agent, CloudWatch Unified Agent 
*  Elastic Beanstalk: collection of logs from application 
*  ECS: collection from containers 
*  AWS Lambda: collection from function logs 
*  VPC Flow Logs: VPC specific logs 
*  API Gateway 
*  CloudTrail based on filter 
*  Route53: Log DNS queries


## Cloudwatch Log Insights

* Search and analyze log data stored in CloudWatch Logs 
* Example: find a specific IP inside a log, count occurrences of “ERROR” in your logs…
• Provides a purpose-built query language

            1. Automatically discovers fields from AWS services and JSON log events
            1. Fetch desired event fields, filter based on conditions, calculate aggregate statistics, sort events, limit number of events…
            1. Can save queries and add them to CloudWatch Dashboards
* Can query multiple Log Groups in different AWS accounts 
* It’s a query engine, not a real-time engine

## Cloudwatch Logs - S3 Export

* Log data can take up to 12 hours to become available for export
* The API call is CreateExportTask
* Not near-real time or real-time… use Logs Subscriptions instead

## Cloud wath logs subscription

* Get a real-time log events from CloudWatch Logs for processing and analysis
* Send to Kinesis Data Streams, Kinesis Data Firehose, or Lambda
* Subscription Filter – filter which logs are events delivered to your destination

![image](https://github.com/udaykumar129/AWS/assets/94217899/693dc3c4-4b42-4bc9-b61e-4a8883d3146d)

## CloudWatch Logs Aggregation Multi-Account & Multi Region

![image](https://github.com/udaykumar129/AWS/assets/94217899/6cede571-0e6f-4c08-b5ad-41522ce23df4)

## Cloud watch logs subscription - Cross Account

![image](https://github.com/udaykumar129/AWS/assets/94217899/5b4b41d0-9c4b-44da-b4a9-489472b2e696)

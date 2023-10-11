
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

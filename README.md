# EC2 Monitoring with CloudWatch & SNS

**AWS EC2 | Amazon CloudWatch | Amazon SNS**

## Project Overview
This was my first introductory AWS project, focused on understanding cloud infrastructure monitoring and automated alert notifications. I launched an EC2 instance, configured Amazon CloudWatch alarms to monitor CPU utilization, and integrated Amazon SNS to receive email notifications when alarm conditions were triggered.

## Objectives
- Understand the basics of Amazon EC2 and cloud infrastructure.
- Monitor EC2 instance CPU utilization using Amazon CloudWatch.
- Configure CloudWatch alarms with a defined threshold.
- Integrate Amazon SNS for automated email notifications.

## Implementation
1. **EC2 Instance Setup:** Launched a `t3.micro` EC2 instance in the Mumbai (ap-south-1) region.
2. **CloudWatch Monitoring:** Used the AWS/EC2 CPUUtilization metric to monitor instance performance.
3. **Alarm Configuration:** Created a CloudWatch alarm with a CPU utilization threshold of 30%, evaluated over a 300-second period.
4. **SNS Integration:** Configured Amazon SNS email notifications to receive alerts when the CloudWatch alarm changed state.
5. **Alert Verification:** Verified the alarm status and received an email notification describing the alarm state change.

## AWS Services Used
- **Amazon EC2:** Provides the virtual server for monitoring.
- **Amazon CloudWatch:** Collects metrics and monitors EC2 performance.
- **Amazon SNS:** Sends automated email notifications based on CloudWatch alarm events.

## Key Learnings
- Understanding the fundamentals of AWS cloud infrastructure.
- Creating and managing EC2 instances.
- Monitoring CPU utilization through CloudWatch metrics.
- Configuring alarm thresholds and evaluation periods.
- Integrating CloudWatch with SNS for automated notifications.
- Understanding basic cloud monitoring and alerting workflows.

## Project Outcome
Successfully configured an EC2 monitoring setup with CloudWatch and SNS email notifications. This introductory project helped me understand how AWS monitoring services work together to track cloud resources and notify users about changes in resource status.

This was my second hands-on introductory AWS project which helped me become familiar with AWS console and AWS services.

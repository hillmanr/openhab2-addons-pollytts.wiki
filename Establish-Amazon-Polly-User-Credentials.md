1.) Sign up for AWS

When you sign up for Amazon Web Services (AWS), your AWS account is automatically signed up for all services in AWS, including Amazon Polly. You are charged only for the services that you use. For example, I use AWS lamda service to host an Amazon echo skill I built. Free tier is 1 Million request per month. I've never had a charge.


2.) Create an IAM User

Services in AWS, such as Amazon Polly, require that you provide credentials when you access them so that the service can determine whether you have permissions to access the resources owned by that service. Within the AWS console, You can create access keys for your AWS account to access the Polly API. You will need three items 1) access key, 2) secret key, and 3) server region to configure the Openhab Polly voice service.

Directions are Here: 
<http://docs.aws.amazon.com/polly/latest/dg/setting-up.html>
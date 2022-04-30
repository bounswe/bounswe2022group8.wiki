![AWS-EC2](https://user-images.githubusercontent.com/44376034/166119881-a354e600-5740-41eb-80fa-cfc07fb4c66d.png)

## What is AWS EC2?
* AWS (Amazon Web Services) is a comprehensive, evolving [cloud computing](https://azure.microsoft.com/en-us/overview/what-is-cloud-computing/#:~:text=Simply%20put%2C%20cloud%20computing%20is,resources%2C%20and%20economies%20of%20scale.) platform provided by Amazon. Cloud computing is an internet-based computing service in which large groups of remote servers are networked to allow centralized data storage, and online access to computer services or resources. One of these services provided by AWS is [Amazon Elastic Compute Cloud](https://aws.amazon.com/ec2/) (EC2), which allows users to have at their disposal a virtual cluster of computers, available all the time, through the Internet.

## Terminology
* _Instances_: Virtual computing environments.
* _Amazon Machine Images (AMIs)_: Preconfigured templates for your instances that package the bits you need for your server (including the operating system and additional software).
* _Instance Types_: Various configurations of CPU, memory, storage, and networking capacity for your instances.
* _Instance Store Volumes_: Storage volumes for temporary data that's deleted when you stop, hibernate, or terminate your instance.
* _Amazon EBS Volumes_: Persistent storage volumes for your data using Amazon Elastic Block Store (Amazon EBS)
* _Elastic IP addresses_: Static IPv4 addresses for dynamic cloud computing.
* _Virtual Private Clouds (VPCs)_: Virtual networks you can create that are logically isolated from the rest of the AWS Cloud, and that you can optionally connect to your own network.

## Research / Useful Links
* [Introduction to Amazon EC2](https://www.youtube.com/watch?v=TsRBftzZsQo): Brief introduction to the concept.
* [Set up to use Amazon EC2 on Windows](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/get-set-up-for-amazon-ec2.html): Official tutorial to set up AWS EC2 on Windows. 
* [Amazon EC2 Basics&Instances Tutorial](https://www.youtube.com/watch?v=iHX-jtKIVNA&list=PLt1SIbA8guuvvqyRA7BJMrSVtsrGD8fvo): Covers launching an AWS EC2 instance.
* [Tutorial: Deploy a "hello, world!" application with CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/tutorials-windows.html): Tutorial that shows how to deploy a single webpage to a single Windows Server Amazon EC2 instance running Internet Information Services (IIS) as its web server. Example webpage displays a simple "Hello, World!" message.
   * CodeDeploy is a deployment service that automates application deployments to Amazon EC2 instances, on-premises instances, serverless Lambda functions, or Amazon ECS services.
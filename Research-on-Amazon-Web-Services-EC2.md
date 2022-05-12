![AWS-EC2](https://user-images.githubusercontent.com/44376034/166119881-a354e600-5740-41eb-80fa-cfc07fb4c66d.png)

## What is AWS EC2?
* AWS (Amazon Web Services) is a comprehensive, evolving [cloud computing](https://azure.microsoft.com/en-us/overview/what-is-cloud-computing/#:~:text=Simply%20put%2C%20cloud%20computing%20is,resources%2C%20and%20economies%20of%20scale.) platform provided by Amazon. Cloud computing is an internet-based computing service in which large groups of remote servers are networked to allow centralized data storage, and online access to computer services or resources. One of these services provided by AWS is [Amazon Elastic Compute Cloud](https://aws.amazon.com/ec2/) (EC2), which allows users to have at their disposal a virtual cluster of computers, available all the time, through the Internet.
* EC2 aims to make life easier for developers and their teams by providing secure and resizable compute capacity in the cloud and allowing users to pay only for what they used.  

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
* [AWS EC@ Tutorial for Beginners](https://www.youtube.com/watch?v=8TlukLu11Yo): This tutorial teaches about the very basics of EC2 and it is very helpful to get familiar with the terminology. 
* [AWS Elastic Beanstalk Deploy (Video)](https://www.youtube.com/watch?v=4tDjVFbi31o) : This video is a tutorial for deployment using elastic beanstalk. It seems quite straightforward so I think we should consider using beanstalk. Video also uses a lot of the same tools used in class, so it's a good watch.
* [EC2 vs Elastic Beanstalk](https://stackoverflow.com/questions/25956193/difference-between-amazon-ec2-and-aws-elastic-beanstalk) : "In the case that you want to reduce system operations and just focus on the website, then Elastic Beanstalk would be the best choice for that. Elastic Beanstalk supports a PHP stack (as well as others). You can keep your site in version control and easily deploy to your environment whenever you make changes. It will also setup an Autoscaling group which can spawn up more EC2 instances if traffic is growing". If you want to read more of the discussion about EC2 vs EB, please head over to the linked page.
* [Deploying a Django application to Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django.html): If we prefer using Elastic Beanstalk, probably this is the tutorial we need when we come to the stage of deployment.
* [Deploying a Web Application on Amazon EC2](https://aws.amazon.com/getting-started/guides/deploy-webapp-ec2/#:~:text=It%20is%20designed%20to%20make,on%20Amazon's%20proven%20computing%20environment.): Step-by-step instructions to build and deploy first web application using Amazon EC2. Example project for the guide is also available.
* [A developer experience for deploying a full-stack web application](https://www.freecodecamp.org/news/lessons-learned-from-deploying-my-first-full-stack-web-application-34f94ec0a286/) : May be helpful for better understanding. Such diagram is also provided in it:

![eBec3M2S8ovEMvyboray1w2JoZn1kp3uueXY](https://user-images.githubusercontent.com/98259272/166145187-38f28fe1-b038-46b5-8cb3-799b6cce32c3.png)
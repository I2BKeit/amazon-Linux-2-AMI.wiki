
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Overview
Tutorial: Get started with Amazon
EC2 Linux instances
Use this tutorial to get started with Amazon Elastic Compute Cloud (Amazon EC2). You'll learn how
to launch, connect to, and use a Linux instance. An instance is a virtual server in the AWS Cloud. With
Amazon EC2, you can set up and configure the operating system and applications that run on your
instance.
When you sign up for AWS, you can get started with Amazon EC2 using the AWS Free Tier. If you created
your AWS account less than 12 months ago, and have not already exceeded the free tier benefits for
Amazon EC2, it won't cost you anything to complete this tutorial because we help you select options
that are within the free tier benefits. Otherwise, you'll incur the standard Amazon EC2 usage fees from
the time that you launch the instance until you terminate the instance (which is the final task of this
tutorial), even if it remains idle.
Related tutorials
• If you'd prefer to launch a Windows instance, see this tutorial in the Amazon EC2 User Guide for
Windows Instances: Get started with Amazon EC2 Windows instances.
• If you'd prefer to use the command line, see this tutorial in the AWS Command Line Interface User
Guide: Using Amazon EC2 through the AWS CLI.
Contents
• Overview (p. 9)
• Prerequisites (p. 10)
• Step 1: Launch an instance (p. 10)
• Step 2: Connect to your instance (p. 11)
• Step 3: Clean up your instance (p. 11)
• Next steps (p. 12)
Overview
The instance launched in this tutorial is an Amazon EBS-backed instance (meaning that the root volume
is an EBS volume). You can either specify the Availability Zone in which your instance runs, or let Amazon
EC2 select an Availability Zone for you. Availability Zones are multiple, isolated locations within each
Region. You can think of an Availability Zone as an isolated data center.
When you launch your instance, you secure it by specifying a key pair (to prove your identity) and a
security group (which acts as a virtual firewall to control ingoing and outgoing traffic). When you connect
to your instance, you must provide the private key of the key pair that you specified when you launched
your instance.
9
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Prerequisites
Prerequisites
Before you begin, be sure that you've completed the steps in Set up to use Amazon EC2 (p. 5).
Step 1: Launch an instance
You can launch a Linux instance using the AWS Management Console as described in the following
procedure. This tutorial is intended to help you quickly launch your first instance, so it doesn't cover all
possible options. For information about advanced options, see Launch an instance using the new launch
instance wizard (p. 605). For information about other ways to launch your instance, see Launch your
instance (p. 603).
To launch an instance
1. Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/.
2. From the EC2 console dashboard, in the Launch instance box, choose Launch instance, and then
choose Launch instance from the options that appear.
3. Under Name and tags, for Name, enter a descriptive name for your instance.
4. Under Application and OS Images (Amazon Machine Image), do the following:
a. Choose Quick Start, and then choose Amazon Linux. This is the operating system (OS) for your
instance.
b. From Amazon Machine Image (AMI), select an HVM version of Amazon Linux 2. Notice
that these AMIs are marked Free tier eligible. An Amazon Machine Image (AMI) is a basic
configuration that serves as a template for your instance.
5. Under Instance type, from the Instance type list, you can select the hardware configuration for your
instance. Choose the t2.micro instance type, which is selected by default. The t2.micro instance
type is eligible for the free tier. In Regions where t2.micro is unavailable, you can use a t3.micro
instance under the free tier. For more information, see AWS Free Tier.
6. Under Key pair (login), for Key pair name, choose the key pair that you created when getting set
up.
10
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Step 2: Connect to your instance
Warning
Do not choose Proceed without a key pair (Not recommended). If you launch your instance
without a key pair, then you can't connect to it.
7. Next to Network settings, choose Edit. For Security group name, you'll see that the wizard created
and selected a security group for you. You can use this security group, or alternatively you can select
the security group that you created when getting set up using the following steps:
a. Choose Select existing security group.
b. From Common security groups, choose your security group from the list of existing security
groups.
8. Keep the default selections for the other configuration settings for your instance.
9. Review a summary of your instance configuration in the Summary panel, and when you're ready,
choose Launch instance.
10. A confirmation page lets you know that your instance is launching. Choose View all instances to
close the confirmation page and return to the console.
11. On the Instances screen, you can view the status of the launch. It takes a short time for an instance
to launch. When you launch an instance, its initial state is pending. After the instance starts, its
state changes to running and it receives a public DNS name. If the Public IPv4 DNS column is
hidden, choose the settings icon ( ) in the top-right corner, toggle on Public IPv4 DNS, and
choose Confirm.
12. It can take a few minutes for the instance to be ready for you to connect to it. Check that your
instance has passed its status checks; you can view this information in the Status check column.
Step 2: Connect to your instance
There are several ways to connect to your Linux instance. For more information, see Connect to your
Linux instance (p. 640).
Important
You can't connect to your instance unless you launched it with a key pair for which you have the
.pem file and you launched it with a security group that allows SSH access from your computer.
If you can't connect to your instance, see Troubleshoot connecting to your instance (p. 1778) for
assistance.
Step 3: Clean up your instance
After you've finished with the instance that you created for this tutorial, you should clean up by
terminating the instance. If you want to do more with this instance before you clean up, see Next
steps (p. 12).
Important
Terminating an instance effectively deletes it; you can't reconnect to an instance after you've
terminated it.
If you launched an instance that is not within the AWS Free Tier, you'll stop incurring charges for that
instance as soon as the instance status changes to shutting down or terminated. To keep your
instance for later, but not incur charges, you can stop the instance now and then start it again later. For
more information, see Stop and start your instance (p. 666).
To terminate your instance
1. In the navigation pane, choose Instances. In the list of instances, select the instance.
11
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Next steps
2. Choose Instance state, Terminate instance.
3. Choose Terminate when prompted for confirmation.
Amazon EC2 shuts down and terminates your instance. After your instance is terminated, it remains
visible on the console for a short while, and then the entry is automatically deleted. You cannot
remove the terminated instance from the console display yourself.
Next steps
After you start your instance, you might want to try some of the following exercises:
• Learn how to remotely manage your EC2 instance using Run Command. For more information, see
AWS Systems Manager Run Command in the AWS Systems Manager User Guide.
• Configure a CloudWatch alarm to notify you if your usage exceeds the Free Tier. For more information,
see Tracking your AWS Free Tier usage in the AWS Billing User Guide.
• Add an EBS volume. For more information, see Create an Amazon EBS volume (p. 1427) and Attach an
Amazon EBS volume to an instance (p. 1431).
• Install the LAMP stack. For more information, see Tutorial: Install a LAMP web server on Amazon Linux
2 (p. 25).
12
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Best practices for Amazon EC2
To ensure the maximum benefit from Amazon EC2, we recommend that you perform the following best
practices.
Security
• Manage access to AWS resources and APIs using identity federation, IAM users, and IAM roles. Establish
credential management policies and procedures for creating, distributing, rotating, and revoking AWS
access credentials. For more information, see IAM Best Practices in the IAM User Guide.
• Implement the least permissive rules for your security group. For more information, see Security group
rules (p. 1375).
• Regularly patch, update, and secure the operating system and applications on your instance. For more
information about updating Amazon Linux 2 or the Amazon Linux AMI, see Manage software on your
Linux instance in the Amazon EC2 User Guide for Linux Instances.
• Use Amazon Inspector to automatically discover and scan Amazon EC2 instances for software
vulnerabilities and unintended network exposure. For more information, see the Amazon Inspector
User Guide.
Storage
• Understand the implications of the root device type for data persistence, backup, and recovery. For
more information, see Storage for the root device (p. 105).
• Use separate Amazon EBS volumes for the operating system versus your data. Ensure that the volume
with your data persists after instance termination. For more information, see Preserve Amazon EBS
volumes on instance termination (p. 696).
• Use the instance store available for your instance to store temporary data. Remember that the data
stored in instance store is deleted when you stop, hibernate, or terminate your instance. If you use
instance store for database storage, ensure that you have a cluster with a replication factor that
ensures fault tolerance.
• Encrypt EBS volumes and snapshots. For more information, see Amazon EBS encryption (p. 1600).
Resource management
• Use instance metadata and custom resource tags to track and identify your AWS resources. For
more information, see Instance metadata and user data (p. 762) and Tag your Amazon EC2
resources (p. 1758).
• View your current limits for Amazon EC2. Plan to request any limit increases in advance of the time
that you'll need them. For more information, see Amazon EC2 service quotas (p. 1772).
• Use AWS Trusted Advisor to inspect your AWS environment, and then make recommendations when
opportunities exist to save money, improve system availability and performance, or help close security
gaps. For more information, see AWS Trusted Advisor in the AWS Support User Guide.
Backup and recovery
• Regularly back up your EBS volumes using Amazon EBS snapshots (p. 1459), and create an Amazon
Machine Image (AMI) (p. 102) from your instance to save the configuration as a template for
launching future instances. For more information on AWS services that help achieve this use case, see
AWS Backup and Amazon Data Lifecycle Manager.
13
Amazon Elastic Compute Cloud
User Guide for Linux Instances
• Deploy critical components of your application across multiple Availability Zones, and replicate your
data appropriately.
• Design your applications to handle dynamic IP addressing when your instance restarts. For more
information, see Amazon EC2 instance IP addressing (p. 1084).
• Monitor and respond to events. For more information, see Monitor Amazon EC2 (p. 988).
• Ensure that you are prepared to handle failover. For a basic solution, you can manually attach a
network interface or Elastic IP address to a replacement instance. For more information, see Elastic
network interfaces (p. 1138). For an automated solution, you can use Amazon EC2 Auto Scaling. For
more information, see the Amazon EC2 Auto Scaling User Guide.
• Regularly test the process of recovering your instances and Amazon EBS volumes to ensure data and
services are restored successfully.
Networking
• Set the time-to-live (TTL) value for your applications to 255, for IPv4 and IPv6. If you use a smaller
value, there is a risk that the TTL will expire while application traffic is in transit, causing reachability
issues for your instances.
14
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Install LAMP on Amazon Linux 2022
Tutorials for Amazon EC2 Instances
Running Linux
The following tutorials show you how to perform common tasks using EC2 instances running Linux. AWS
provides Amazon Linux 2022, Amazon Linux 2, and the Amazon Linux AMI. For more information, see
Amazon Linux 2, Amazon Linux 2022, and Amazon Linux AMI. For video tutorials, see AWS Instructional
Videos and Labs.
Tutorials
• Tutorial: Install a LAMP web server on Amazon Linux 2022 (p. 15)
• Tutorial: Install a LAMP web server on Amazon Linux 2 (p. 25)
• Tutorial: Install a LAMP web server on the Amazon Linux AMI (p. 35)
• Tutorial: Configure SSL/TLS on Amazon Linux 2022 (p. 44)
• Tutorial: Configure SSL/TLS on Amazon Linux 2 (p. 59)
• Tutorial: Configure SSL/TLS with the Amazon Linux AMI (p. 74)
• Tutorial: Host a WordPress blog on Amazon Linux 2022 (p. 84)
• Tutorial: Host a WordPress blog on Amazon Linux 2 (p. 93)
Tutorial: Install a LAMP web server on Amazon
Linux 2022
The following procedures help you install an Apache web server with PHP and MariaDB (a community-
developed fork of MySQL) support on your Amazon Linux 2022 instance (sometimes called a LAMP
web server or LAMP stack). You can use this server to host a static website or deploy a dynamic PHP
application that reads and writes information to a database.
Important
These procedures are intended for use with Amazon Linux 2022, which is still in Preview phase.
You may access the official AMIs in the AWS Management Console by using the search filters
'Amazon Linux 2022' and 'Owner: Amazon images' on the Community AMI page, or click directly
from the Amazon Linux 2022 news post. If you are trying to set up a LAMP web server on a
different distribution, such as Ubuntu or Red Hat Enterprise Linux, this tutorial will not work. For
Amazon Linux AMI, see Tutorial: Install a LAMP web server on the Amazon Linux AMI (p. 35).
For Ubuntu, see the following Ubuntu community documentation: ApacheMySQLPHP. For other
distributions, see their specific documentation.
Option: Complete this tutorial using automation
To complete this tutorial using AWS Systems Manager Automation instead of the following tasks, run the
AWSDocs-InstallALAMPServer-AL2 Automation document.
Tasks
• Step 1: Prepare the LAMP server (p. 16)
• Step 2: Test your LAMP server (p. 19)
• Step 3: Secure the database server (p. 20)
• Step 4: (Optional) Install phpMyAdmin (p. 21)
15
Amazon Elastic Compute Cloud
User Guide for Linux Instances
Step 1: Prepare the LAMP server
• Troubleshoot (p. 24)
• Related topics (p. 24)
Step 1: Prepare the LAMP server
Prerequisites
• This tutorial assumes that you have already launched a new instance using Amazon Linux 2022, with
a public DNS name that is reachable from the internet. For more information, see Step 1: Launch an
instance (p. 10). You must also have configured your security group to allow SSH (port 22), HTTP (port
80), and HTTPS (port 443) connections. For more information about these prerequisites, see Authorize
inbound traffic for your Linux instances (p. 1357).
• The following procedure installs the latest PHP version available on Amazon Linux 2022, currently 7.4;.
If you plan to use PHP applications other than those described in this tutorial, you should check their
compatibility with 7.4.
To prepare the LAMP server
1. Connect to your instance (p. 11).
2. To ensure that all of your software packages are up to date, perform a quick software update on
your instance. This process may take a few minutes, but it is important to make sure that you have
the latest security updates and bug fixes.
The -y option installs the updates without asking for confirmation. If you would like to examine the
updates before installing, you can omit this option.
[ec2-user ~]$ sudo yum update -y
3. Install the latest versions of Apache web server, and PHP packages for Amazon Linux 2022.
[ec2-user ~]$ sudo yum install -y httpd wget php-fpm php-mysqli php-json php php-devel
To set up a LAMP web server on Amazon Linux 2, see Tutorial: Install a LAMP web server on Amazon
Linux 2 (p. 25).
4. Install the MariaDB, software packages. Use the dnf install command to install multiple software
packages and all related dependencies at the same time.
[ec2-user ~]$ sudo dnf install mariadb105-server
You can view the current versions of these packages using the following command:
yum info package_name
5. Start the Apache web server.
[ec2-user ~]$ sudo systemctl start httpd
6. Use the systemctl command to configure the Apache web server to start at each system boot.
[ec2-user ~]$ sudo systemctl enable httpd
You can verify that httpd is on by running the following command:
16

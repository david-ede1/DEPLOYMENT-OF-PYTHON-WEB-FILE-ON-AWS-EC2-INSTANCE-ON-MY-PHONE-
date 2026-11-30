# INTRODUCTION
To start this practical, it is necessary to have an AWS account. Everything will be done on the console.
In this chapter we will create a VPC and EC2 Instance.
# Creating the VPC and EC2 
## The VPC
To create the VPC is actually easy. All you need to do is log into the AWS console, search for VPC, then tap create new VPC. but ensure the name of the VPC IS Known because we are using it for the EC2 about to be created. I won't push on that too much
![Virtual network flow](EC2_images/Virtual_network_flow.png)
&emsp;&emsp;&emsp;&emsp;&emsp; ***My VPC Network Flow***
## The EC2
I won't show a step by step guide to create an EC2 Instance since that will be spoon-feeding, but there are some important things I will mention.
### Key things to note when creating an EC2 Instance:
1. **Choosing a VPC and Subnet Preferences for VPC:**\
One thing in creating AWS EC2 is to choose a VPC, and that VPC to be chosen should be the VPC which was initially created. **Choose the just created VPC**  
Subnet Preferences will also be suggested, Choose the **Public Subnet ID** to make your EC2 Instance to be accessible from the internet and to access the internet. Without the Public Subnet, SSH from system to connect to server won't work neither will trying to browse the IP work.
2. **Adding .pem key:**  
![SSH creation](EC2_images/SSH_creation.png)
&emsp;&emsp;&emsp;&emsp;&emsp; ***My SSH Key Creation***\
A .pem is a text encoding format capable of storing SSH Keys and other encrypted Cryptographic Data. This key can be created during the creation of an EC2 Instance if you don't have an existing Key and it is then downloaded to your system.
4. **Choice of EC2 AMI (Amazon Machine Image):**
![AMI instance](EC2_images/AMI_Instance.png)
&emsp;&emsp;&emsp;&emsp;&emsp; ***Choosing an Amazon Machine Image(AMI)***  
   You can choose a variety, I choose Ubuntu during this session, but you can choose any one, but just take note of your choice because it will be needed when trying to log into the EC2 Instance. Your key should be kept private and stored safely.

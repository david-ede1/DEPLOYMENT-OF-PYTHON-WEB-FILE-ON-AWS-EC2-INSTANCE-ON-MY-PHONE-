# SECURITY GROUPS
Security groups are Security policies that secures the EC2 instance; Whereas the NACL secures at subnet level, the security group secures as instance level. The security has inbound and outbound rules. This our Security Group was created during the point of the creation of the EC2 Instance, every EC2 instance must have at least one. If you don't pick one, AWS attaches the VPC's default security group automatically

## Inbound Rules
The inbound rules determines who can access the EC2 instance, and at default the security groups blocks all Inbound address and ports. So you have to allow the rule you need.

![Security Group Inbound rule](Security_image/Security_group_inbound1.png)

***[First Scroll page]***

![Security Group Inbound 2](Security_image/Security_group_inbound2.png)

***[Second Scroll page]***


We can see that after creating the EC2 Instance one rule was added that is port 22(which is the SSH) and this is what enables us to connect to the EC2 Server and remotely operate it.
And we can also see there is another rule I allowed which is port 8001. because this was the port I really used for the program.(8050 in the previous, was just an example). without allowing that port, our Program will not be able to access the EC2, since its blocked.

## Outbound Rules
The outbound rules set rules which determine the websites or port the EC2 Instance can access, at default security groups allows all Outbound (the EC2 instance accessing data from the internet).

![Security Group Outbound rule](Security_image/Security_Groups_outbound.png)

***Image of the security group Outbound Rule***

The only thing a security group allows you to do is to allow rules, it don't explicitly block rules, except by deleting default rules for outbound and explicitly allowing the ones you want, and not placing or adding that particular rule to be blocked in the Inbound rules.

## CONCLUSION
so we only need to adjust the inbound rules, the outbound rules is fine, allowing our EC2 instances acces to any website if needed.
with port 22, and the port of the program allowed, in this case mine is 8001, I can access the EC2 Instance through my .pem key directly on port 8001, the port I choose for my Python web.

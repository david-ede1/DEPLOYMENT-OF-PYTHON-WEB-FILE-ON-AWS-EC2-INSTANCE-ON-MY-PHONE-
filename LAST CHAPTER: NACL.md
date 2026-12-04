# WHAT IS NACL
NACL stands for Network Access control List, like the security group, it secures the network but this time on a subnet level, so it therefore secures a wider range of the network, the subnet, so if a security group allows a rule but NACL blocks it, then that rule will be blocked, so our NACL must then allow the Port 22 and port of program. It is automatically created when we created our VPC in chapter 1. Get it 🥰.

## NACL Inbound and outbound Rules
NACL Inbound rule by default allows all traffic, also for outbound it also allows all traffic, and unlike Security Groups, you can explicitly block a particular traffic in NACL, and if a rule is blocked in NACL, even if allowed in security group, it is still inaccessible. It acts as the first layer of security.

## RULE NUMBERS
One thing to note about NACL is the rule numbers.
This is a view of NACL:

![NACL First Rule](NACL_IMAGES/NACL_FIRSTRULE.png)

***NACL(Network Access List) view***

**The NACL reads the lowest rule number first and execute that rule, before reading the next lowest; so if there is a higher rule that defies that of a lower one, the higher rule is discarded, so the Lower rule is executed.**

After connecting to our EC2 Instance through a port(mine was 8001), ensure it's connected, we have gone through how to connect to our EC2 Server, in chapter 2.
Next we enter our browser on EC2 Instance page on AWS, we copy our Public IPv4 address, then we go to a new tab on browser and type our IP Address and our port number, let's imagine the IP address is 51.X.X.X and the port number is 7050, we then type: http://51.X.X.X:7050 and if the program you run was the same I ran in chapter 2, i.e 
```bash
python3 -m http.server <your-port-number>
```
Then it display something like this:

![Python Built-in Web](NACL_IMAGES/Python_builtin_web.png)

***Python Built-in Web***
# Let's play with rule number law
Let's say we want to block our port number so it will not be able to access the EC2 Instance, and we want to deny it with our NACL, and we click edit inbound rule, and touch add new rule and in it we give it a rule number of 200, and deny it, see view:

![NACL Deny Test 1](NACL_IMAGES/NACL_DENY_TEST1.png)

***NACL Rule number 1st***
If you copy the link to the program in another tab, it still runs that is because the rule with the lowest rule number(NACL DEFAULT allow all) allows all traffic including our Port number and the rule number we used to deny the port number was a higher rule number, and remember NACL executes the lowest rule number and if the higher rule number defies it, the higher rule number is neglected, here.
so if we try this, making the rule number of port 

![NACL Deny Test 2](NACL_IMAGES/NACL_DENY_TEST2.png)

***NACL Rule number 1st***
We'll see that the link will not open, so it works, so return things back to the way they were, click edit inbound rule and delete the rule 110, that denies the port, so the link will reshow:

![Python Built-in Web](NACL_IMAGES/Python_builtin_web.png)

🥰🤗🥰   THANKS   🥰🤗🥰

# CONNECTING TO MY EC2 INSTANCE
So we will try to connect to the EC2 Instance we just created in Chapter 1.
NOTE:*I didn't really want to take a lot of screenshots here because of safety of my pem key.*


## Step 1: Setting of command Line Interface:
I used Termux since I was connecting from a Phone,

![Termux Image](Termux_images/termux_img.png)


There is really not much difference if you are using different system OS, provided the OS of your EC2 is the same as my EC2 Instance(Ubuntu), but if not, there is still no problem, except that the code might change a little, for example to list file in Linux instance is 'ls' but Windows instance is 'dir'.
so My EC2 Instance is Ubuntu Linux, and I connect from my android using Termux, It's understood.

## Step 2: CONNECTING
I install ssh on my termux, most windows terminal already have ssh installed so no need for this if using windows terminal: 
``` bash
pkg install openssh
```
ssh will reject my key, I'd I use it directly from my android folder because android shared folder does not meet Linux file permission rule appropriately so I copy it to my termux home folder, it'll be able to access the key. and then rewrite permissions since in this stance, key can only be accessed as executable only.
```bash
cp ~/storage/downloads/<your-key>.pem ~/
chmod 400 ~/<your-key>.pem
```
If you are using windows terminal, please ignore this first three parts.But type this part, this code is actually what connects to THE EC2 Server.
```bash
ssh -i ~/<your-key>.pem ubuntu@<public-ip>
```
replace <your-key> with your key name and same for the public IP with your EC2 IP address,
But note that depending on the kind of OS you choose for your EC2 what you write after the key may not be Ubuntu:
e.g, for debain 
```bash
ssh -i ~/<your-key>.pem admin@<public-ip>
```
for Amazon Linux:
```bash
ssh -i ~/<your-key>.pem ec2-user@<public-ip>
```
then the rest step by step:
```bash
sudo apt update
python3 -m http.server 8050
```
so the last code start Python in built web server, and it will therefore listen on Port 8050. so anywhere if the Public IPv4 of your EC2 Instance is typed alongside that port(8050) this python web will run.
but because of the limitations of maybe my phone memory, Termux disconnect if I leave that interface after about 1-2 minutes. so I looked for a code that will not stop the Program from running even if termux disconnects.
```bash
nohup python3 -m http.server 8050 &
```
so just by typing, let's imagine my IP address is 51.71.73.33, so if port 8050 was used, then that means if you type:
http://51.71.73.33:8050 in a browser it will open the Pythons inbuilt web app, since that is what is running in my EC2 on Port 8050. Note this is just an example it is not the actual Ip address of my EC2.
BUT in order for this to work, there are some rules that must be in right place (Security Groups and NACL), that leads to the next Chapter.

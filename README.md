# proxmox
my journey to proxmox and what i have set up
After building a new desktop i decided to repuprose my old Dell Optiplex 9010 into a dedicated homelab server with the sole puprose of learning virtualization,self-hosting and Lonux administration while running services from my homenetwork 
curent stack includes an Ubuntu Server to host a Minecraft Server 
a second Ubuntu Server VM for a Hermes Agent deployment enviroment 
a RedHat Enterprise Linux VM which functions as an NFS Server 
a second RedHat Enterprise Linux VM to prepare for the RedHat Exams

During the initial Proxmox installation i accidentally configured the management interface with an incorrect subnet 
Instead of aasigning an address that matched my home network I assigned a worng subnet that resulted in several problems such as
the Proxmox web interface was inaccessible and i was unable to SSH to the server and connectivity issues 

# how I solved it 
after seeing that i'm unable to connect and ping the server i decided to troubleshoot 
firstly I used ip addr to see if the server had any access to my home network 
after veryfing that i had no connectivity using nano i edited the /etc/network/interfaces file in order to correct my mistake by assigning the correct subnet 
finaly i used systemctl restart so the system could apply the changes i made to the /etc/network/interfaces file and once the system had rebboted network connectivity was restored and i was finally able 
to connect to the Proxmox web interface and SSH to the server 

# what i learned 
during the whole proccess i learned about 
Linux network troubleshooting
basic virtualization concepts 
static IP configuration 
VM management and resource allocation 
Self-hosting fundamentals
Proxmox administration

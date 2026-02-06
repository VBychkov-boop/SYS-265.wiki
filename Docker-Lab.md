### Creating Ubuntu Virtual Environment
## Step 1
* Login into champuser, and continue to make a new account.

`sudo adduser Victoria`

* Continue to add the admin user into group.

`sudo usermod -aG sudo Victoria`



* Verify with `sudo whoami`

## Configure the Network
Instead of the usual setup, I use:
`sudo vi /etc/netplan/00-installer-config.yaml`
I continued to configure my network as follows:

<img width="331" height="285" alt="image" src="https://github.com/user-attachments/assets/014dff0c-0791-440d-85dd-735f9502adb9" />

After saving the vi file, continue with:
`sudo netplan apply`

Change the DNS, fallback DNS, and Domain.

<img width="1129" height="667" alt="image" src="https://github.com/user-attachments/assets/d31d5311-fe06-43ba-80e6-0ab39895c40d" />
Check if domain is in place correctly with `systemctl status`

Continue on with other general setups.
## General name things
`sudo hostnamectl set-hostname docker01-Victoria`
This should change your name. Check your name with:
`hostname -f`
This should be your output
<img width="368" height="63" alt="image" src="https://github.com/user-attachments/assets/da410ec0-8697-4053-b4c6-c6032790defc" />

## Disable Root SSH Login
Exit, then login to your Docker login.

Edit the file with:
`sudo vi /etc/ssh/sshd_config`
Change "PermitRootLogin" to no.
<img width="1067" height="796" alt="image" src="https://github.com/user-attachments/assets/6c1b765e-c1d6-4172-a934-32e41dbad865" />

Remove the # to uncomment it.

Restart the service:
`sudo systemctl restart ssh`

## Configure Domain Search Suffix
Edit this file to resolve the DNS
`sudo vi /etc/systemd/resolved.conf`


Add your account to the following
<img width="766" height="362" alt="image" src="https://github.com/user-attachments/assets/4ae31bd6-787f-4a81-b27d-7362590eaeae" />


## SSH From MGMT
Continue to SSH into Docker from MGMT as you normally would
<img width="801" height="540" alt="image" src="https://github.com/user-attachments/assets/b33ead24-a48c-4bc9-bd5b-09c731d5d1bc" />



Test Ping

<img width="957" height="531" alt="image" src="https://github.com/user-attachments/assets/75582634-7fa5-4298-8a6a-6eb26ed97ae3" />


## Installing Docker
Follow the instructions given on the official website:

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

Follow 1-3
<img width="583" height="155" alt="image" src="https://github.com/user-attachments/assets/d5307285-4ea6-4c54-81b1-9d0e96ad0630" />
Add docker into -aG 

## Add to PTR Record
Go to Server Manager on MMGMT server, go to DNS and hover MGMT and continue to DNS manager. Continue to forward lookup zone, and add the following information:

<img width="547" height="393" alt="image" src="https://github.com/user-attachments/assets/ff40ceb7-e6ac-4b5e-9173-7be10dbf6e9d" />


If for some reason, this does not work (like it did in my case) you can also add the PTR record through the AD server.
<img width="901" height="371" alt="image" src="https://github.com/user-attachments/assets/d310ebd5-f65c-4538-bdb8-c7a6a38c8f3f" />

Run this command, and then use DnsServerResourceRecord to verify.

Continue to your docker online, with your hostname, and port number.
<img width="460" height="146" alt="image" src="https://github.com/user-attachments/assets/2438199e-e80f-4f8c-b893-b7199e126ca5" />



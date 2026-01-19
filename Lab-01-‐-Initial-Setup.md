## Lab 01 - Setting up VM for class

Step 1: FW01 Setup
<img width="594" height="71" alt="image" src="https://github.com/user-attachments/assets/11b64a95-da44-466e-81cf-30ec0fd1212d" />
Before starting, make sure that you add 2 network devices- One assigned to the WAN, and the second assigned to LAN-Bychkov network.

<img width="734" height="450" alt="image" src="https://github.com/user-attachments/assets/f2f7ed64-1a99-498a-a25a-c0523fa0a724" />
It should look something similar to this. Continue to configure IP addresses:
Select option 2, Pick 1 - WAN

<img width="729" height="401" alt="image" src="https://github.com/user-attachments/assets/eabc673a-1de8-4bac-9ec2-3bf72b89ad57" />
Statically setup all needed requirements.

For LAN Setup, continue to do similar setup:
Pick interface 2 - LAN (vmx1)
● Enter the new LAN IPv4 address: 10.0.5.2
● Enter the new LAN IPv4 subnet bit count: 24
● For a LAN press <ENTER> for none: <ENTER>
● Enter the LAN IPv6 address: <ENTER>
● Do you want to enable the DHCP server on LAN?: n
● Do you want to revert to HTTP as the webConfigurator protocol? : n

After its done, it should look like this: 
<img width="725" height="320" alt="image" src="https://github.com/user-attachments/assets/69e9954e-39cf-4585-b0a1-868ba6d06b0f" />

(make sure it goes vtnet0 and then vtnet1 or else it wont work. learned that the heard way.)
ping 8.8.8.8 through shell to test connectivity
<img width="983" height="640" alt="image" src="https://github.com/user-attachments/assets/62d20807-3dc4-4daa-a352-cd7b9440fe74" />

## Windows 10 - WKS01 Setup

# Connect to the internet!
enter computer management -> Local users and groups -> right click the drop down, and make a new user
after makijng new user and password, you should see it in the dropdown menu.
<img width="626" height="493" alt="image" src="https://github.com/user-attachments/assets/d4961483-cc94-48f0-8460-845a56f74149" />

Create a new local admin account: viki

login and test connectivity there just in case
user this configuration:
<img width="473" height="470" alt="image" src="https://github.com/user-attachments/assets/863326c9-11f6-437a-a33e-281353e9e6c2" />

head to Pfsense and login, you should be greeted with this
<img width="832" height="519" alt="image" src="https://github.com/user-attachments/assets/2f21dab4-14ad-4b5f-9e97-3d88cc3ac209" />
going through with pfsense, change setting
hostname: fw01-victoria
domain: victoria.local
DNS: 8.8.8.8
<img width="727" height="382" alt="image" src="https://github.com/user-attachments/assets/e2a77927-71ae-4b62-8267-205198cdb3c6" />
Unchecl RFC 1918 Private networks in step 4:
<img width="930" height="212" alt="image" src="https://github.com/user-attachments/assets/286dcb9a-dffd-4fc5-917b-5681dd2db108" />


## AD01 - Server core
Make sure AD001 Is on the SYS265LAN

login with default login, and change password.\

press 8, and then continue to press 1.

To statically input configuration, type 1 (as mentioned above) and then continue to configure the regular network settings.
<img width="606" height="188" alt="image" src="https://github.com/user-attachments/assets/7fa7829c-bb1a-48e5-aeb2-d1bfd32c2be6" />


Continue to go to powershell (15) after reboot, and then use CLI to install AD, create a new forest with a domain name of victoria.local.

<img width="640" height="168" alt="image" src="https://github.com/user-attachments/assets/92f4ef59-0d83-4af3-8d8a-0c66d03785ef" />


Install the forest with this command: 
<img width="689" height="123" alt="image" src="https://github.com/user-attachments/assets/a48ac8c0-e433-4426-a823-bf71d2023e1b" />

read throiugh install prompts, itll take a second and it will reboot. When completed, you should be able to see that youre the domain admin of victoria.local and not the previous AD account. 


## MGMT01 Setup

Configure like normal, change adapter to the LAN.

configure IP all as normal 
Join to domain install RSAT features, Including
Active directory tools, DNS manager, group policy management
add ad01 to the Server manager managed servers

Domain User Config

Create different domain users through the active directory and computers:
victoria.bychkov (standard) and victoria.bychkov-adm

-adm to admins

DNS config

Create a reverse lookup zone for 10.0.5.0 , and create A record for fw + ad + mgmt

Domain Join Workstation

Simply change WKS dns to "point" towards AD, and join the dokmain to the wks.





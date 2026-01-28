## General Overview for Network Management setup

### Create sudo user for web server IE
`sudo useradd -m Victoria && sudo passwd victoria {password here}`

Add user to wheel
`sudo usermod -aG wheel Victoria`
Also change the default password, dont forget it passwd root if anything

Change hostname to Victoria `sudo hostnamectl set-hostname `web-01-victoria`

### Network configuration through Static IP + DNS

`sudo nmcli con mod ens18 ipv4.addresses 10.0.5.200/24`
`sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2`
`sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"`
`sudo nmcli con mod ens18 ipv4.dns-search "victoria.local"`
`sudo nmcli con mod ens18 ipv4.method manual`
`sudo nmcli con mod ens18 connection.autoconnect yes`
`sudo nmcli con down ens18 && sudo nmcli con up ens18`

put it up and down just in case
`sudo systemctl restart NetworkManager`
`systemctl status NetoworkManager`


### Disable root SSH
sudo vi /etc/ssh/sshd_config
PermitRootLogin no
sudo systemctl restart sshd


ssh as normal through PuTTy

Put ip into which server you'd like to connect to 

### SNMP Setup (web01)
Backup config

`sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup`
`sudo truncate -s 0 /etc/snmp/snmpd.conf`
(^this creates a blank file to work with)


**### IMPORTANT PART: Configuration **
`sudo vi /etc/smnp/snmpd.conf`

`com2sec myNetwork 10.0.5.0/24 SYS265`
`group myROGroup v2c myNetwork`
`view all include .1 80`
`access myROGroup "" any noauth exact all none none`
Important to note: if absolutely anything is wrong here, it will NOT work. Be very aware of what you write.


Enable the service:
`sudo systemctl enable snmpd --now`
`sudo firewall-cmd --permanent --add-port=161/udp`
`sudo firewall-cmd --reload`

Now its running through port 161 with the second command.

Test the client on NMON01

Installation:
sudo dnf install -y net-snmp-utils iputils


### Windows RDP (MGM01/AD01)

Enable RDP (PowerShell on target):
`Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0`
`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`


### tcpdump  SNMP capture on web01

sudo dnf install tcpdump -y 

sudo tcpdump -i ens18 -s0 -A -c 10 port 161



I knew nothing about SNMP prior to this lab.


Simple Network management protocol is a simple protocol that is used to often monitor, manage, or configure devices and any device that connections to the internet.
It is most often used to maintain uptime and high bandwith network operations. 

Key aspects of SNMP:
- Components: Uses a manager/agent model in where the management system queries devices that store data in Management Information Base (MIB)
- Functions: Performs different tasks like retrieving device status, monitoring CPU and bandwidth, and sending alerts (traps? i think thats what the upcoming project is) when issues arive.
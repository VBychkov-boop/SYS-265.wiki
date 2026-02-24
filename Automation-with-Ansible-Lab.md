## Environment setup

Setup the Linux environments as usual. Power down web, nmon, and docker. Keep AD, FW, MGMT, and WKS.

Change all the Network devices to LAN.
<img width="501" height="187" alt="image" src="https://github.com/user-attachments/assets/1eea2963-f73d-47c6-a36f-781c80735a7e" />

## Configure controller
After doing this, continue with setting up admin accounts for Linux devices.

Since I am on an Ubuntu device for controller, instead of the regular wheel add, use:

`sudo usermod -aG sudo Victoria`

Continue to change hostname:

`sudo hostnamectl set-hostname controller-Victoria`

If you cant see your hostname, run on Victoria:

`sudo chsh -s /bin/bash Victoria`

This command turns shell into bash. Log out, and then log back in. 

Continue to make a new deployer user with sudo permissions.

<img width="450" height="106" alt="image" src="https://github.com/user-attachments/assets/e51d8a1b-b471-433d-b964-2905ebd9d909" />

### Network Configuration for Controller

On Ubuntu:

Navigate and configure: /etc/netplan/00-installer-config.yaml

`cd /etc/netplan`

`sudo vi 00=installer-config.yaml`

Network configuration should look something like this:
<img width="574" height="241" alt="image" src="https://github.com/user-attachments/assets/48e5fa47-49d9-41ef-93dc-657c95f2c254" />

Be wary with yaml spaces. One space too much can screw everything up. 

To apply: 

`sudo netplan apply`
`ip addr`
`ip addr show route`

Verify all correct configuration.

Continue to install NMTUI 

<img width="842" height="203" alt="image" src="https://github.com/user-attachments/assets/6ddd399b-5377-4892-8c63-6f442498ae68" />

if it fails, use

`sudo apt update`

`sudo apt install network-manager`


Add a AAA host and PTR record.

<img width="511" height="374" alt="image" src="https://github.com/user-attachments/assets/e18d9f25-7f5e-4c5b-b837-49e951eda7cc" />


### Disable SSH root login

`sudo vi /etc/ssh/sshd_config`

*PermitRootLogin with no 

* Save then restart service



# # Ansible Install

On controller-victoria:
``sudo apt install ansible sshpass python3-paramiko ``


### ### Passwordless Login

* Create the directory and file /etc/sudoers.d/sys265 on all linux systems

* Add the following line to the files, this will allow the deployer sudo user to elevate without a password which is neccesary for ansible deployment

<img width="616" height="69" alt="image" src="https://github.com/user-attachments/assets/919b97e9-1f9f-47ed-bd09-d9df585e971a" />


## 


On deployer user on controller, make an RSA keypair with a passphrase private key and using ssh-copy-id, add deployer@controller to deployer accounts on both ansible 1 and 2.

* On C1 : `ssh-keygeb` to generate the key

* Copy the key to the other two boxes with `ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname
 - Check the username is the same deployer one

*  `eval $(ssh-agent)` will start the ssh agent.

* `ssh-add -t 14400` will increase the time before needing to authenticate again (4 hours here)

<img width="508" height="112" alt="image" src="https://github.com/user-attachments/assets/5ed515af-e820-4516-9876-eb193010db49" />

# First Ansible Run

* Setup the directory hierarchy and inventory file on controller-yourname. This is under the assumption that ansible1-victoria and a will resolve through DNS. Run the first ansible ping:

* From controller, as deployer user: 

```bash
mkdir -p ansible/roles
cd ansible/
echo ansible01-savannah >> inventory.txt
echo ansible02-savannah >> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
```

### Categorizing hosts by Type in ansible.

Update inventory.txt to categorize your ansible host by type. Then continue to ping test against the hosts under thew [webmin] tag


## Wemin playbook installation

Ansible Galaxy is a hub that contains scripts. Im using a simple script here with NTP.

I used: 

`ansible-galaxy install geerlingguy.ntp -p roles/`

To freate a new playbook:

vi ~/ansible/roles/ntp.yml

```bash
--- 
- name: NTP SYS265
  hosts: ansible01-victoria
  become: true
  roles:
   - geerlingguy.ntp
```

Run the playbook:

`ansible-playbook -i inventory.txt roles/ntp.yml`

<img width="544" height="150" alt="image" src="https://github.com/user-attachments/assets/0ca5103d-a7bb-4a68-a43d-294835f5e8d2" />

This shows that the NTP service is active and running. 

* NTP syncs all the servers' locks in sync with each other with the real time. Its good for:

* Log files - timestamps HAVE to be accurate across all servers to troubleshoot issues.

* Security - SSL certs and authentication systems rely on accurate time

* Consistency


# Windows

Open services on MGMT01. Look for the OPENssh Server in there. If its not installed, do so.

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

Setup Powershell as the default shell for SSH.

```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

Continue to SSH from controller to mgmt01

`sudo nano /etc/hosts `

Then Add:

`10.0.5.10 mgmt01-victoria`

Then ssh in.

## Update inventory.txt on the CONTROLLER

First:
`nano ~/ansible/inventory.txt`

Then:

```bash
ansible01-victoria

[webmin]
ansible02-victoria

[windows]
mgmt01-victoria

[windows:vars]
ansible_shell_type=powershell
```

Continue with: 

`ansible windows -i inventory.txt -m win_ping -u victoria.bychkov-adm@mgmt01-victoria --ask-pass`


Sucessful win_ping

<img width="642" height="74" alt="image" src="https://github.com/user-attachments/assets/5277f9df-e142-4514-b4b7-250b19770b85" />


## WKS Prep

* Add wks01 o the inventory windows category 
* Open on port 22/tcp on wks
`netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22`

`netsh advfirewall firewall add rule name="Open Port 22" dir=out action=allow protocol=TCP localport=22`




### New Playbook - Choc  install

Make a new playbook named windows_software.yml. The purpose of this is to use download programs like chocolatey, 7 zip and notepad++. This will create a usual YAML file.

```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

Save, then run 

`cat ~/ansible/roles/windows_software.yml`


run to check: 

`ansible-playbook -i inventory.txt roles/windows_software.yml -u victoria.bychkov-adm --ask-pass`

It will ask for a password, enter it. 

<img width="914" height="84" alt="image" src="https://github.com/user-attachments/assets/403a0724-5f77-4e05-92e1-3fcb67b23eab" />


## Back to Windows..

Run:

`C:\ProgramData\chocolatey\bin\choco.exe list`

Output should look like this:

<img width="610" height="205" alt="image" src="https://github.com/user-attachments/assets/c69ed6fd-72b2-4d4a-830a-9f3d0ff83a33" />


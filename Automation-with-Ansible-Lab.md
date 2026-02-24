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


### The trouble with one offs build

* How many of you can rebuild the network management or file systems project multiple times without mistake? Is your documentation good enough for another team to do the same?

* Technologies such as Ansible, Puppet and Chef enable infrastructure as Code (IaC)

* Technologies such as vSphere, Zen, and to some extent Docker abstract Infrastructure such as a Service (IaasS)

* The two combined allow SysAdmins to repeatedly and consistency build, maintain, protect and defend systems at scale.

## What is Ansible?

* Developed by Red Hat; Written in Python.

* An open-source automation engine used for configuration management and application deployment.

* Uses YAML for a human-readable "source of truth."

DOCKER VS  ANSIBLE


**Docker**

* Primary goal: Containerization and app isolation

* State: immutable: You destroy and replace

* Managed via: Docker Engine / Kubernetes

* Best for: Packaing an application

**Ansible**

* Primary Goal: Configuration and Orchestration



## Connecting to targets: SSH vs WinRM

Anisvle does not use a propietary protocol. It speaks the native language of the OS.

* Linux: Uses SSH

* Windows: uses WinRM


### The inventory file

* The "address book" of your infraastructure

* Lists hostname or IP addresses

* Allows grouping for webservers, databases etc

* Format: Can be .ini or .yaml.

### Inventory Example (INI) - A plant text human readable config file used to store setting for software applications.
[web]

192.168.1.10

web02.company.Ian

[db]

db-prod-01.company.Ian


### Modules: The unit of Action

* Small pieces of code that do specific work (install a packet, restart a service)

* over 3k built in modules


### Repeatable: The golden rule

( Running the same operation multiple times in the same outcome

* if the system is already in the "Desired state", Ansible does nothing.

* Cyber value: Eliminates "configuration drift" - ensuring servers don't deviate from the secure baseline.


### Introduction to Playbooks

* The instruction manual for your automation

* Written in YAML

* maps a group of hosts to a series of tasks.

Ansible roles

* Role provide a standardized directory structure (tasks, vars, files, templates)

* Promotes DRY (Don't Repeat Yourself) architecture.

### Privilege escalation

* How ansible gains admin rights

* Uses sudo on Linux and runas(admin) on Windows


### Handlers

* Tasks that only run when Notified by another task

* Classic use case: Only restart the Apache service if the configuration file actually changed.

### Verify and run the Playbook

1. Before executing, CHECK YOUR SYNTAC:
ansible-playbook harden_web.yml -i hosts.ini --syntax-check

2. Dry Run (Check mode):
ansible-playbook harden_web.yml -o hosts.ini --check

3. Execute the playbook

ansible-playbook harden_web.yml -i hosts.ini
\

## Error handling and debuggin
\
* ignoring_errors: yes for non critical failures

* failed_when for custom failure logic

* Use the debug module to print variable values during development


## Configuration = Documentation

* A well construction and commented ansible playbook or role in conjunction with a well though out inventory file can serve as both code and documentation

* While you are learning the in's and out's of Ansible, you will want to document the Ansible ad-hoc and playbook commands you use.

## Key words

* Plays: high-level goals
* Tasks: Individual steps
* Use "lineinfile" module to modify system config
* Handlers = handlers reside at bottom of playbook, indented at the same levels as tasks.
*  "notify:restart SSh"  this triggers a handler to restart the service but only if the file was changed
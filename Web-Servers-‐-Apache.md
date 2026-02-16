### Web Server
What is a Web Server?
* A user agent, a web browser, initiates communication by making a request for a specific resource  using HTTP

* The server responds with
 - Content of that resource
 - Or an error message


## Service Side scripting
* Used to generate HTML documents dynamically ("on-the-fly") as opposed to returning static documents.
* Primarily used for retrieving and/or modifying information from databases
* Behavior of the web site can be scripted in separate files, while the actual web server software


## Client side scripting

* Client side scripts are embedded in a websites HTML markup (HTML files on server0
* The scripting language must be supported and compatible with the browser
* The browser temporarily downloads that code, and then, apart from the server, processes it to build the final HTML page that is rendered to the server.
Pros/cons

### Pros:
* open source ad maintained by the Apache software foundation
* Uses a compiled module architecture:
* Extends the core functionality including:
 - server-side programming languages
 - authentication schemes
 - TLS/SSL (mod_ssl)
 - proxy module (mod_proxy)
 - URL rewriting module (mod_rewrite)

## Apache server: Virtual Host 
Virtual Hosting
- Allows one Apache installation to serve many different web sites.
* For example, one machine with one Apache installation (AKA 1 IP address) could simultaneously serve:
- www.example.com
- www.example.org

All have a thing called a host file in our VMS..
- /etc/host
It is where we all start our name resolution.


## Assessment 

Consists of 2 key items
- Parsing 2 provided pcap files
- Using 2 provided clean VMs, where you build from scratch everything to provide HTTPS
- Configure internet
-  Named account
- For CA/Web server portion, recommend building a 'play book; to help you study and prepare those stages to configure those VMs via VMWare Workstation and practice them repeatedly.
- Pay attention to firewall configs and what ports are allowed
- Setup DHCP
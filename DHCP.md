## Configuring WKS01 to use DHCP.

* Login to wks01 as your domain account

## Open network Adapter settings

* Go into Settings, right click the network icon in the system tray

* Select Open Networks and internet settings

* Click change adapter options

Confiugre Network Afdapter

* Right click your network adapter

* Select Properties

* select IPv4

* Click properties

## Set to obtain automatically

Change the settings:

Before (Static):

 Use the following IP address: 10.0.5.X
 Use the following DNS server: 10.0.5.5

After (DHCP):

 Obtain an IP address automatically
 Obtain DNS server address automatically

Click Ok then CLOSE

## Verify DHCP lease 

* In command prompt, open ipconfig /all and you should see all 


Test DNS resolution
nslookup ad01-victoria

Test internet
ping google.com

Test gateway
ping 10.0.5.2

If gateway is missing: 
Open Server Manager → Tools → DHCP
Expand ad01-victoria → IPv4 → Scope [10.0.5.0]
Right-click Scope Options → Configure Options
Check ☑ 003 Router
In the box, type: 10.0.5.2
Click Add
Click OK

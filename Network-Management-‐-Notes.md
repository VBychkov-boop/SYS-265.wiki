Notes 1/20/2025

Network Management
- Implies that you are actually and proactively managing resources connected to your network and not waiting for problems.
- Proactive versus reactive response to many system problems and issues
- Systems can be queried about their general health


Various Methods
* SNMP (Today's Lab)
* Proprietary Agents
* Log centric systems
* Homegrown 
*We will examine SNMP, and students groups will pick another


### SNMP

*** Simple Network Management Protocol**
- Usually the least common denominator for Network management
- Version 1 + 2 == not secure
- A _community string_ is basically a password, sent in clear text and defaulted to "public", i used to access Read-Only resources
- _Version 3 _supports encryption, but many legacy devices do not support v3.

Row 1 would have their own community string from me to the last person on the row (in class), but I wouldnt see row 2 or 3. 

A community string is hub-like
SNMP is layer 7 because you install and configure it 

### Database Driven
*Three components
- Managed device
- SNMP Service/Agent (runs on the device)
-  Network Management System

*Management Information Base (MIB)
- Contains a Hierarchical list of Object identifiers (OIDs) 
- SNMP Compliant systems map OIDS to system parameters that someone can Query the system location OID on multiple services and the


### Ports and Protocols
- pfSense supports SNMP
- When enabled, it will listen to requests to port 161/UDP
- An external system (typically a management system) will use an SNMP client to query fw01 for SNMP based information.
- This is a client -> server pull method
*SNMP Get/Set requests

### Traps
* An alternative is to set a condition on the SNMP enabled device, where when a certain threshold is reached (ex: CPU temp)
- The device will send an SNMP Trap to a management system listening on UDP/162 for a more proactive response
- SNMP trap/inform


### The Lab
- Enable existing SNMP agent on fw01 
- Configure a management system to launch SNMP queries(nmon01)
- Install SNMP agents on
- AD01
- web01
- Command line tests

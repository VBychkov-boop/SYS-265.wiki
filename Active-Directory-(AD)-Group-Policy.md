## GPOs: Putting the Uberin Admin Powers

Group Policy Objects

* Tons of policy settings affecting User and Computer objects within Active Directory (AD)
 - Computer policies (read from boot to prompt)
 * Specify system behavior, app settings, security settings, startup/shutdown scripts independent of any accounts across a system

* User Policies 

 * Specify system behavior, app settings, security settings, logon/logoff scripts related to specific successfully logged in account


GPO: Settings take precedence 

Within AD, group policies are inherited and cumulative

Local GPOs are applied first, and then:
-> Site (physical network topology, i.e Joyce <=> lakeside <=> Foster)

-> Domain (administrative domain, i.e cyber.local)

-> Organization Unit (OU) (admin hierarchy, i.e SYS-265)

-> Sub-OU (more admin hierarchy, i.e. Section_05)
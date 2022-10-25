Configuration of file server, including sconfig tool
In this lab, a file server, later named FS01-JAMES, was cabled (virtually) to the LAN and added to the JAMES domain. Pointer and A records (see lab 5 ) were also created for this new machine. Network, as well as hostname, configuration were all done from a built-in UI tool found in Windows Server Core invoked with the command sconfig. The following were entered as the specs for this new machine:

IP: 10.0.5.8
Subnet Mask: 255.255.255 (/24)
Default Gateway: 10.0.5.2
DNS Server: 10.0.5.6
Server name: FS01-JAMES
Domain: JAMES
File Service Tools
To properly enable the file server to function on the domain, as well as to control it via the GUI machine remotely, a feature was first added to ad02 via the Add Roles and Features wizard. The boxes checked to do this were:

File Services Tools
File Server Resource Manager Tools
The file server was then added in and ad02 configured with OU structures as outlined in the section below. After that, the File Server Resource Manger feature was directly added to the fs01 server. Once it was allowed through the firewall, a quickshare could be made on the file server and configured to let the group "sales-users" have full control. This allowed only those users in the security group to access the files there.

OU structure
Several Organizational Units were added to the domain to support the structure of the activities done in the lab. As noted below, several users and groups were also added to the same end. These OU's were added specifically to the active directory at ad02.

OU's

SYS-255
Users
Groups
Computer
Objects

Users "alice" and "bob" were both added to the "Users" OU
Group "sales-users" was added to the "groups" OU
After this setup, user alice was assigned to the "sales-users" group, while bob was not.
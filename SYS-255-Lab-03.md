[https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view](https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view)
This lab was run totally on VMs, as all labs from this course will be. This means that all "cabling" for ethernet was actually done via virtual connections in virtual machine software, specifically VSphere. All systems were turned on and "cabled" by switching their network to SYS255-02-LAN-lenora.batcher, or the local LAN that was the object of the labs.

nmtui Network Setup (Static IP in CentOS)
There are a few ways to set up an internet connection via static IP on CentOS, but the one recorded here is perhaps the simplest, as others involve directly editing the config files of the system. Instead, a tool called nmtui (defined in more detail under the "commands" section below) is used as a more clear-cut, user-friendly method. The steps to set up a static IPv4 address are outlined below.

enter command "nmtui" in terminal

select the "edit a connection" option by highlighting it and pressing enter

select the connection you wish to modify (in this case, ens192)

navigate down to the IPv4 section and enter the following settings:

Address: IPv4 address separated by dots with cidr notation for subnet. Address used for this lab was 10.0.5.3/24.
Gateway: IPv4 default gateway address. This lab used 10.0.5.2.
DNS servers: enter any DNS servers in IPv4 format. This lab used 10.0.5.5
Search domains: enter any domains connected to for searching, etc. This lab used the previously created domain of lenora.local
leave other settings at default and select at the bottom of the screen to exit.

restart network services by entering the command systemctl restart network.
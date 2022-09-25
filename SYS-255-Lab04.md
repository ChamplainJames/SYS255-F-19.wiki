A single DHCP connection was then specified with the following details by editing the /etc/dhcp/dhcpd.conf file. The configuration matches that displayed in the man pages for dhcpd.

subnet: 10.0.5.0
routers: 10.0.5.2
subnet-mask: 255.255.255.0
domain-name: "james.local"
domain-name-servers: 10.0.5.5
range (zones): 10.0.5.100 to 10.0.5.150, totaling about 50 available host ID's.

DHCP messages used:

Release: this packet came through when the ipconfig /release command was given in the windows client, and specifies to the DHCP server that the client would like to rescind its borrowing of the IP address it had previously.
Discover: this message is sent out at the beginning of the ipconfig /renew command. It is a broadcast going out from port 68 requesting a new IP address.
Offer: this packet is a unicast sent back to the requesting client from the server offering an IP address. In the various header elements, there can be seen sections for the subnet-mask, the router, domain name, message type, and lease time, among other things.
Request: this is the reply of the client saying that it agrees to the offered terms (address) and wishes to lease it. In here I found a lot of similar option flags to the offer message, but this time I saw mroe relating to the actual requested IP addres, such as option (50).
ACK: this is the final message of the interaction, wherein the server lets the client lease the address and sends this message to acknowledge it. It again contains much of the same general information the previous few packets did, such as domain and router data. Other:
Ports used: both port 67 an 68 are routinely used by DHCP, one for the client and one for the server. In the packet capture, one can see that the ports used toggled betweent hese two as requests and replies bounced back and forth in the negotiations.
Unicast vs broadcast: up until the final acknowledgement, the client used broadcasts to communicate with the server, while the server replied only with unicasts.
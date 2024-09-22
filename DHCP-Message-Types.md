DHCP Discover Message:

**Overview:** The DHCP Discover message is the initial broadcast sent by a client looking for available DHCP servers. It contains the client’s MAC address and any options it wishes to request.
**Wireshark Analysis:** Filtered for dhcp.msgtype == 1. The packet reveals the client’s MAC address and the initial request to locate a DHCP server.
**Key Findings:** The client uses the MAC address to identify itself, and the Discover message helps the DHCP server to recognize the client and prepare an offer.

***

**DHCP Offer Message:**

**Overview:** The DHCP Offer message is sent by the DHCP server in response to a Discover message. It includes the IP address being offered to the client.
**Wireshark Analysis:** Filtered for dhcp.msgtype == 2. This packet includes details such as the offered IP address and lease time.
**Key Findings:** The server provides the client with an IP address and other network settings, preparing the client for configuration.

***

DHCP Request Message:

**Overview:** The DHCP Request message is sent by the client to request the offered IP address from the server. It can also be used for renewal or rebinding.
**Wireshark Analysis:** Filtered for dhcp.msgtype == 3. The packet details the client’s request for a specific IP address and includes any additional options.
**Key Findings:** This message confirms the client’s choice of the offered IP address and signals the server to allocate it.
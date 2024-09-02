A **network protocol** defines rules and conventions for communication between network devices.
	**Includes:** - Mechanisms for devices to identify and make connections with each other
Formatting rules that specify how data is packaged into messages.
Rules on how those data “packages” are sent and received.

Network Layering Models
The fundamental abstraction used to collect protocols into a unified whole is known as a layering model.
Why use layers? :
To concentrate on one aspect of communication at a given time.
Dividing protocols into layers helps both protocol designers and implementers manage 



***


**Protocol Model** - This model matches the structure of a particular protocol suite. For example: the TCP/IP model.
**Reference Model** - describes what has to be done at a particular layer, but not prescribing how it should be accomplished. For example, the OSI model.

***

Network Layering Models
The fundamental abstraction used to collect protocols into a unified whole is known as a layering model.

**Application Layer (Layer 7)**
Network: The data that the computer is sending/receiving
“I would like to view the webpage [www.google.com](http://www.google.com/)”
Letter: The body of the letter
		“To whom it may concern, I would like to commend your organization for the excellent service I received…”

**Presentation Layer (Layer 6)**
Network: Compression, encryption, other encoding
Letter: is it in code, abbreviated (texting?)

**Session Layer ( Layer 5)**
Network: Session setup and teardown
Letter: Tracking Number


**Transport Layer (4)**
Network: Port numbers tell receiver what application the data is for
Port 80 - http web traffic
Port 25 - SMTP e-mail
Port 22 - SSH

**Network Layer (3)**
Network: IP addresses of sender and receiver
Letter: Street address and zip code of sender and receiver

**Data Link Layer (2)**
Network: Defines how the packets get onto the media
When is it safe to send - prevent collisions
Is the recipient ready to receive
Letter: How do you get it to the postal service?
Carrier pick up from your mailbox
Take it to Post Office
Drop it in mailbox

**Physical Layer (1)**
Network: Physically send the bits over media
Copper wires
Fiber optic
Radio waves
Letter: what service to use
USPS
UPS
FedEx




## Docker-Compose for RouterOS Container

This repository contains a docker-compose.yml file to deploy a Docker container running RouterOS using the ferilagi/ros7:amd64 image. This setup is configured to expose various ports and services typically used by RouterOS, and it connects the container to an external network called network-dev.

## Requirements
- Docker
- Docker Compose
- A configured external network (network-dev)

## Services
routeros2 (Container: publicgw.net)

This service runs RouterOS inside a Docker container. It uses the ferilagi/ros7:amd64 image, and is configured with several ports and services exposed.

Key Configuration:

Container Name: publicgw.net

Image: ferilagi/ros7:amd64

Restart Policy: unless-stopped

Privileged Mode: Enabled

Cap Add: NET_ADMIN

Devices: /dev/net/tun

**Exposed Ports:**
SSH: 2222:22
Telnet: 2223:23
HTTP: 88:80
API: 8728:8728
API SSL: 8729:8729
WINBOX: 8291:8291
L2TP: 1701
IPSec: 500, 500/udp, 4500/udp, 1701/udp
PPTP: 1723
OpenVPN: 1194:1194/udp, 443
VNC: (optional) 5900:5900
DHCP Server: 67:67/udp
SNMP: 161/udp, 162/udp
DHCP Client: 68/udp
FTP: 2221:21

**Network Configuration:**
- Connected to an external network network-dev
Static IP: 172.18.111.10

## Setup and Usage
**Clone the Repository:**
Clone this repository to your local machine.

git clone <repository_url>
cd <repository_directory>


## Start the Service:
**Use Docker Compose to start the container:**
''docker-compose up -d
This will pull the required image and start the routeros2 container in detached mode.

**Access the RouterOS Container:**
You can access the RouterOS container using SSH:
''ssh -p 2222 admin@localhost

Or use other services such as Telnet or Winbox as needed.

**Stop the Service:**
To stop the container, run:

''docker-compose down

External Network (network-dev)

This setup assumes you have an external Docker network named network-dev. If this network does not exist, create it with the following command:

docker network create network-dev

Notes

The container runs in privileged mode and is granted additional capabilities (NET_ADMIN) to manage networking.

The exposed ports correspond to typical RouterOS services, including SSH, HTTP, Winbox, OpenVPN, and more.

The configuration includes both UDP and TCP ports for various protocols, such as L2TP, IPSec, and OpenVPN.

If you need the VNC service, uncomment the line - "5900:5900" under ports.

This README.md provides an overview of how to use the docker-compose.yml file, including setup, configuration, and how to start/stop the services. Let me know if you need further customization!

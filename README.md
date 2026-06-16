# enterprise-network-simulation
I built a small enterprise network simulation in Cisco Packet Tracer. It has three internal departments — IT, HR, and Finance — a DMZ with a web server, and a router acting as both the gateway and firewall.
VLANs

"I segmented the network into three VLANs — VLAN 10 for IT, 20 for HR, 30 for Finance. VLANs logically separate traffic on the same physical switch, so HR and Finance can't talk to each other at Layer 2 even though they're on the same switch."

Router-on-a-Stick

"Since I only had one router, I used a technique called router-on-a-stick. The router has one physical interface connected to the switch, but it's divided into subinterfaces — one per VLAN. Each subinterface acts as the default gateway for that VLAN. The switch port connecting to the router is set as a trunk, so all VLAN traffic flows through that single link."

Trunking

"The trunk port carries traffic from all VLANs using 802.1Q tagging — basically each packet gets a tag identifying which VLAN it belongs to, so the router knows where to send it."

ACLs (Access Control Lists)

"I used ACLs to act as a basic firewall. I wrote rules to block HR from reaching Finance and Finance from reaching HR, while allowing everything else. The ACL is applied outbound on the subinterfaces, so the router enforces it when forwarding traffic between VLANs."

DMZ

"The DMZ — demilitarized zone — is a separate network segment for the web server. It's isolated from internal VLANs but reachable by all of them. In a real network this is where you'd put public-facing servers so that even if they're compromised, the attacker can't directly reach internal systems."

Inter-VLAN Routing

"Without the router, VLANs can't talk to each other by design. Inter-VLAN routing is what allows traffic to cross from one VLAN to another — the router receives the packet, checks its routing table, and forwards it to the correct subinterface."

"Overall this project simulates how a small company would segment and secure its internal network — separating departments, restricting lateral movement between sensitive teams, and isolating public-facing services in a DMZ. The same principles apply in real enterprise environments, just with dedicated firewalls instead of a single router."

PC0 (IT) <img width="447" height="981" alt="image" src="https://github.com/user-attachments/assets/7d1b889b-964e-469e-90b4-d318fb7fdc79" />

PC1 (HR) <img width="447" height="901" alt="image" src="https://github.com/user-attachments/assets/7529bdf6-35e3-42de-9b7e-a48d7fcfa668" />

PC2 (FINANCE) <img width="453" height="872" alt="image" src="https://github.com/user-attachments/assets/3833063e-0b81-4c77-bc8e-256a6c05096b" />

SERVER <img width="473" height="898" alt="image" src="https://github.com/user-attachments/assets/2474644f-2d60-4365-8c70-eeef4cc09145" />


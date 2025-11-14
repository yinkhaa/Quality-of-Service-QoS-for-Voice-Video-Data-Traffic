Project Overview

This project demonstrates how Quality of Service (QoS) can be implemented in a Cisco network using Packet Tracer.
It focuses on prioritizing:

Voice traffic (VoIP) – Highest priority

Video traffic – Medium priority

Data traffic (default) – Best-effort

Using techniques such as:

Class-Maps

Policy-Maps

LLQ (Low Latency Queuing)

DSCP Marking & Trust Boundaries

QoS applied on outbound WAN interfaces

This is a perfect beginner-to-intermediate hands-on project to showcase networking and QoS skills on GitHub.

📁 Repository Structure
/QoS-PT-Project
 ├── topology.png
 ├── qos_project.pkt
 ├── README.md
 └── configs/
      ├── Router1.txt
      ├── Router2.txt
      └── Switch1.txt

🌐 Network Topology
                 +---------------------+  
                 |       ISP Router    |
                 +----------+----------+
                            |
                         (WAN)
                            |
                   +--------+--------+
                   |     R1 (HQ)     |
                   |  WAN: 10.10.10.1|
                   |  LAN: 192.168.1.1|
                   +--------+--------+
                            |
                     +------+------+
                     |   SW1 (L2)  |
                     +------+------+
                            |
     -------------------------------------------------
     |                       |                       |
   PC-Data              IP Phone/PC            Video Client
 (Data VLAN 30)       (Voice VLAN 20)        (Video VLAN 40)

🎯 Project Goals
Goal	Description
1. Implement QoS Classification	Use class-maps to identify voice, video, and data traffic
2. Mark VoIP Traffic	Assign DSCP EF (Expedited Forwarding – DSCP 46)
3. Apply LLQ Scheduling	Guarantee low latency for VoIP
4. Configure QoS on WAN Interface	Shape and prioritize outbound traffic
5. Test Using Packet Tracer Simulation	Prove prioritization through simulation events
🛠️ Step-by-Step Implementation
1️⃣ VLAN Configuration on Switch (SW1)
enable
conf t
!
vlan 20
 name VOICE
vlan 30
 name DATA
vlan 40
 name VIDEO
!
int range fa0/2 - 4
 switchport mode access
 switchport access vlan 30
!
int fa0/5
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 20
!
int fa0/6
 switchport mode access
 switchport access vlan 40
!
end

2️⃣ Router R1 – VLAN Interfaces (SVIs) & DHCP
conf t
!
interface g0/1.20
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0
!
interface g0/1.30
 encapsulation dot1q 30
 ip address 192.168.30.1 255.255.255.0
!
interface g0/1.40
 encapsulation dot1q 40
 ip address 192.168.40.1 255.255.255.0
!
ip dhcp pool voice
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 option 150 ip 192.168.20.1
!
ip dhcp pool data
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
!
ip dhcp pool video
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1

3️⃣ QoS Classification on Router R1
Create Class-Maps
class-map match-any VOICE
 match ip dscp ef
 match ip precedence 5

class-map match-any VIDEO
 match ip dscp af41
 match ip precedence 4

class-map match-any DATA
 match ip dscp default

4️⃣ Create Policy-Map with LLQ
policy-map QOS-POLICY
 class VOICE
  priority percent 30
 class VIDEO
  bandwidth percent 20
 class DATA
  bandwidth percent 10
 class class-default
  fair-queue

5️⃣ Apply QoS to WAN Interface
interface g0/0
 service-policy output QOS-POLICY

🧪 Testing the QoS Configuration

In Packet Tracer:

1. Use Simulation Mode

Send VoIP traffic → check DSCP EF marking

Send video traffic → check AF41 marking

Send FTP/web/file traffic → best effort

2. Verify Queues
show policy-map interface g0/0


Look for:

VOICE packets transmitted

Priority queue usage

Drop count when congestion occurs

📊 Expected Results
Traffic Type	Priority	DSCP	Queue Behavior
Voice	Highest	EF(46)	LLQ (priority queue)
Video	Medium	AF41	Guaranteed bandwidth
Data	Low	Default	Best effort
📄 Documentation Included

Topology diagram

Packet Tracer file (.pkt)

Full device configurations

Step-by-step implementation guide

QoS verification commands

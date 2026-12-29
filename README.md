#Cisco Catalyst 3850 LACP EtherChannel Configuration (Po10)

📋 Overview

This repository documents the configuration and verification of a Layer 2 EtherChannel (Link Aggregation) using LACP (Link Aggregation Control Protocol) between two Cisco Catalyst 3850 24-Port Layer 3 Switches.

Three physical 1Gbps interfaces on each switch are bundled into a single logical interface (Port-channel 10 / Po10), providing 3 Gbps ($3,000,000\text{ Kbit/sec}$) of aggregated bandwidth, load balancing, and link redundancy.

🏗️ Topology & Device Details

Parameter

Switch 1 (Tbnet)

Switch 2 (HYD-RACK2-L3SWITCH2)

Device Model

Cisco Catalyst 3850 (24-Port L3)

Cisco Catalyst 3850 (24-Port L3)

Management IP

192.168.1.136

192.168.1.133

Port-Channel ID

Po10 (Group 10)

Po10 (Group 10)

Protocol

LACP (active)

LACP (active)

Member Interfaces

Gi2/0/22, Gi2/0/23, Gi2/0/24

Gi1/0/19, Gi1/0/20, Gi1/0/21

Total Bandwidth

$3\text{ Gbps}$ ($3,000,000\text{ Kbit/sec}$)

$3\text{ Gbps}$ ($3,000,000\text{ Kbit/sec}$)

VLAN Assignment

VLAN 1 (default)

VLAN 1 (default)

⚙️ Configuration Steps

1. Switch 1 (Tbnet - 192.168.1.136)

Tbnet# configure terminal
Tbnet(config)# interface range GigabitEthernet2/0/22 - 24
Tbnet(config-if-range)# channel-group 10 mode active
Tbnet(config-if-range)# no shutdown
Tbnet(config-if-range)# end
Tbnet# write memory

2. Switch 2 (HYD-RACK2-L3SWITCH2 - 192.168.1.133)

HYD-RACK2-L3SWITCH2# configure terminal
HYD-RACK2-L3SWITCH2(config)# interface range GigabitEthernet1/0/19 - 21
HYD-RACK2-L3SWITCH2(config-if-range)# channel-group 10 mode active
HYD-RACK2-L3SWITCH2(config-if-range)# no shutdown
HYD-RACK2-L3SWITCH2(config-if-range)# end
HYD-RACK2-L3SWITCH2# write memory

🔍 Verification & Output

1. EtherChannel Summary (show etherchannel summary)

Both switches confirm Po10 is operating at Layer 2 (S) and is in use (U), with all three physical member ports bundled (P).

Switch 1 (Tbnet):

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
10     Po10(SU)        LACP      Gi2/0/22(P)    Gi2/0/23(P)    
                                 Gi2/0/24(P)    

Switch 2 (HYD-RACK2-L3SWITCH2):

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
10     Po10(SU)        LACP      Gi1/0/19(P)    Gi1/0/20(P)    
                                 Gi1/0/21(P)    

2. Port-Channel Interface Status (show interface po10)

Verifies that Port-channel10 is up/up with an aggregated bandwidth of 3000000 Kbit/sec ($3\text{ Gbps}$) and zero input/output errors.

Switch 1 (Tbnet):

Port-channel10 is up, line protocol is up (connected)
  Hardware is EtherChannel, address is bcc4.93a2.4717 (bia bcc4.93a2.4717)
  MTU 1500 bytes, BW 3000000 Kbit/sec, DLY 10 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Full-duplex, 1000Mb/s, link type is auto, media type is N/A
  Members in this channel: Gi2/0/22 Gi2/0/23 Gi2/0/24

Switch 2 (HYD-RACK2-L3SWITCH2):

Port-channel10 is up, line protocol is up (connected)
  Hardware is EtherChannel, address is 580a.2007.d194 (bia 580a.2007.d194)
  MTU 1500 bytes, BW 3000000 Kbit/sec, DLY 10 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Full-duplex, 1000Mb/s, link type is auto, media type is N/A
  Members in this channel: Gi1/0/19 Gi1/0/20 Gi1/0/21

3. VLAN Brief (show vlan brief)

Once bundled, the individual physical member interfaces are replaced by Po10 in the VLAN database (VLAN 1).

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi2/0/1 - Gi2/0/21, Po10

🛠️ Key Takeaways & Best Practices

LACP Active Mode: Configuring mode active on both ends ensures dynamic negotiation and prevents misconfigured link bundling.

Port Consistency: All member ports share identical speed ($1000\text{ Mb/s}$), duplex (Full-duplex), MTU (1500 bytes), and VLAN membership.

Logical Management: Future Layer 2 configurations (such as switching Po10 to trunk mode with switchport mode trunk) should be applied directly to interface Port-channel 10 so changes propagate uniformly across all member interfaces.

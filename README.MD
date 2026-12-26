Practical Task 1:
N01_IP Addressing and subnetting

IT gives you a single block for a small plant: 10.60.5.0/24. Nothing outside it may be used.

Cell A >> S7-1200 >> Must have room for 50 devices
Cell B >> S7-1500 >> Must have room for 20 devices
Engineering >> Laptop >> Must have room for 10 devices 

Requirements:
Each area has its own subnet, in the smallest size that fits, including the gateway.
The subnets don't overlap, and the free space stays in one piece.
The gateway is the first usable address of each subnet.
Each PLC gets the last usable address of its subnet.
The laptop reaches both PLCs from the engineering network.
The unused ports of the switch can't be used by a stranger.


******************* Solution *********************

So for Cell A we have 50 devices
The total addresses we need is 50 Devices + 1 Network address + 1 Broadcast address + 1 Gateway address Total = 53 addresses 
if we round up the address the mask comes 2 to the power 6 that is 64 so the subnet will be 256-64=192  255.255.255.192

This will devide the 256 into 4 64 device section which is suitable for the Cell A but for the other 2 there will be lot of addresses will block 

So we will use VLSM Veriable length subnet mask
So for cell A the mask will remain same 255.255.255.192
for Cell B the total addresses require 20+3=23 so 2 to the power 5 can be used that is 32 so the mask will be 255.255.255.224
for engineering laptop total addresses required 10+3=13 so 2 to the power 4 that is 16 can be use the mask will be 255.255.255.240

now the table
Name >> Network address >> Gateway address >> used device address >> Broadcast address >> subnet mask
Cell A >> 10.60.5.0 >> 10.60.5.1 >> 10.60.5.2 to 10.60.5.51 >> 10.60.5.63 >> 255.255.255.192/26
Cell B >> 10.60.5.64 >> 10.60.5.65 >> 10.60.5.66 to 10.60.5.85 >> 10.60.5.95 >> 255.255.255.224/27
Engineering >> 10.60.5.96 >> 10.60.5.97 >> 10.60.5.98 to 10.60.5.107 >> 10.60.5.111 >> 255.255.255.240/28

Now the engineering laptop need to talk to both the PLC so we need arouter as without router the different subnet cant talk 

Now Lets setup in PLC and router refer document N01_Task1.docx
Set the S7 1200 PLC IP to 10.60.5.62 and laptop ip 10.60.5.62 and ping works and after that changes the laptop IP to 10.60.5.64 and 63 and ping got no response
Set the S7 1500 PLC IP to 10.60.5.94 and laptop ip 10.60.5.94 and ping works and after change to .62 .63 .96 it didnot work 
Now setting for the scalance:
I reset the switch to factory settings and gave it an IP with TIA Portal.
At first I could not create VLANs, because the switch was in 802.1D mode, which ignores VLANs.
After changing it to 802.1Q VLAN Bridge it worked.

Each area got its own VLAN and its own port:

| Port | Device | VLAN | Device IP | Gateway |
|
| P0.1 | S7-1200 | 10 Cell A | 10.60.5.62 | 10.60.5.1 |
| P0.2 | S7-1500 | 20 Cell B | 10.60.5.94 | 10.60.5.65 |
| P0.3 | Laptop | 30 Engineering | 10.60.5.99 | 10.60.5.97 |
| P0.4 to P0.8 | not used | - | - | - |

- P0.1 to P0.3 are untagged, and the Port VID is the same as the VLAN
- These ports accept only untagged and priority tagged frames
- P0.4 to P0.8 are switched off, so a stranger cannot use them
- The switch has the gateway IP of each VLAN and routes between them
  (Single Hop Inter-VLAN Routing)

The laptop reaches both PLCs from the engineering network.


****************************************************************************************************************************

Practical Task 2:
Prove the VLAN isolation (N02)
Situation: an auditor doesn't believe that your cells are separated. "Show me."

Requirements

Cell A, Cell B and Engineering can't reach each other.
A Wireshark capture proves that a broadcast from one VLAN doesn't arrive in another.
A second capture proves that inside the same VLAN, the broadcast does arrive.
The S7-1200's port accepts only the S7-1200. Another device in that port gets no access.

**********************************Solution*************************************
The requirement says no cell or engineering reach to each other but in task one the enginneing was reaching to cell a and b 
So, in scalance XC208 we will untick the single hop inter-vlan routing >> Set values
Next we will se is laptop ping to any of the PLC and record in wireshark, so we ping from laptop to the PLC and ping got destination net unreachable. Means now these 3 VLAN are separate and when we ping outside the subnet ip it check with routing but not reachable.


i reconfigured and tick the intervlan and connected my laptop to s71200 in vlan 10 spare port and changes my laptop ip as per the vlan 10 so now i am in vlan10 and when i ping any IP which is within subnet it broadcast in vlan but when i ping any address outof subnet it dont broadcast also for the IP which the router know the mac it dont broadcast. 

For s71200 port accept only s71200 so what i did i check connection after every connection ok i check information then mac take mac and put in unicast corresponding to the VLAN and port and lock it. After that i connect the cable to P0.1 and set IP accordingly and checked but it dont reach the router. i also check by connecting my cable to the s71200 plc spare port in that case my laptop reaches to s71200 plc but not the router.



****************************************************************************
Practical Task 3:
S615 as router and firewall between the cells (N03)
Situation: in Task 2 the switch could route between the VLANs, but a switch doesn't check who is allowed to talk to whom. Now all traffic between the cells must go through the S615.

Requirements

The S615 is the gateway for Cell A, Cell B and Engineering. The switch doesn't route anymore.
Only one cable between XC208 and S615 (trunk with VLAN 10, 20 and 30).
The trunk is secure: native VLAN not used, only tagged frames.
Engineering reaches both PLCs through the S615.
Proof that the traffic really goes through the S615 and not through the switch.

**********************************Solution*************************************
First I made the drawing with all VLANs, IP addresses and firewall rules.

In scalance XC208 I kept the old gateway IPs and used the next number for the S615:
Cell A (VLAN 10): 10.60.5.2 /26
Cell B (VLAN 20): 10.60.5.66 /27
Engineering (VLAN 30): 10.60.5.98 /28

In XC208 I unticked the single hop inter-vlan routing >> Set values, so the switch can't route and can't bypass the firewall. Then I made P0.4 as trunk: M in VLAN 10, 20 and 30, port VID 999, tagged frames only and ingress filtering on.

I reset the S615 to factory settings and made the same trunk on P1. First the trunk was not working because P1 was not a member of VLAN 10, 20 and 30. So a trunk must be the same on both sides.

After that the S615 could ping the switch, but the switch could not ping the S615. The reason was the firewall page Predefined. Predefined is for traffic to the S615 itself, IP Rules is for traffic through the S615. I allowed ping from all three VLANs, but HTTPS and SSH only from Engineering.

Firewall rules (IP Rules):
0. Accept VLAN 30 to VLAN 10, engineering needs the S7-1200
1. Accept VLAN 30 to VLAN 20, engineering needs the S7-1500
2. Drop VLAN 10 to VLAN 20
3. Drop VLAN 20 to VLAN 10

In TIA Portal I changed the router address of both PLCs to the S615: 10.60.5.2 for the S7-1200 and 10.60.5.66 for the S7-1500. The laptop got 10.60.5.98.

For the configuration I used a spare port. When everything was working I accessed the S615 through VLAN 30 and disabled all spare ports on both devices.

Test: laptop on P0.3 with Wi-Fi off
Ping 10.60.5.62 (S7-1200) replies with TTL 254. It starts at 255, so there is one router in between.
Ping 10.60.5.94 (S7-1500) replies with TTL 29. It starts at 30, so there is one router in between.

But the TTL is the same when the switch is routing, so this alone is no proof. So I disconnected the trunk cable and pinged again, and no ping reached the PLCs. It means the only way is through the S615.

I also connected my laptop to the S7-1200 spare port with a VLAN 10 IP. The laptop reached the S7-1200 but not the S7-1500. This doesn't prove the firewall, because P0.1 is locked to the MAC address of the S7-1200 and my laptop is stopped there before it reaches the S615.

Still open: the two drop rules are set but not tested. This comes in Task 4.
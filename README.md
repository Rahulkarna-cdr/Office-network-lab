# Small Office Network Lab (Cisco Packet Tracer)

A small office network I built in Cisco Packet Tracer to learn VLANs, routing and basic router security. Staff and Guest PCs sit on separate networks, and guests can't reach staff machines.

## What it does
- Two VLANs on one switch: Staff (VLAN 10) and Guest (VLAN 20)
- Router-on-a-stick, so the two VLANs can reach each other through the router
- DHCP on the router for both networks
- An ACL that blocks Guest from reaching Staff
- SSH-only login to the router

## Topology
![Topology](screenshots/topology.png)

One 2911 router, one 2960 switch, four PCs. PC1 and PC2 are Staff (switch ports fa0/1 and fa0/2). PC3 and PC4 are Guest (fa0/3 and fa0/4). The switch connects to the router on g0/1, set up as a trunk.

## Addressing

| Network | VLAN | Subnet | Router address (gateway) | DHCP range |
| --- | --- | --- | --- | --- |
| Staff | 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.11 onward |
| Guest | 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.11 onward |

Addresses .1 to .10 in each network are kept out of DHCP so they stay free for equipment.

## Testing

| Test | Result |
| --- | --- |
| PC1 to PC2 (same VLAN) | Works |
| PC3 to PC4 (same VLAN) | Works |
| PC1 to its gateway, 192.168.10.1 | Works |
| PC3 to its gateway, 192.168.20.1 | Works |
| PC3 to PC1 (Guest to Staff) | Blocked by the ACL |
| SSH from PC1 to the router | Works |

![Ping success](screenshots/ping-success.png)
![Ping blocked](screenshots/ping-blocked.png)

The router's ACL counter goes up every time a guest tries to reach staff:

```
Router#show access-lists
Extended IP access list GUEST-IN
    10 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255 (8 match(es))
    20 permit ip any any
```

More screenshots are in the `screenshots` folder: `show-vlan-brief.png` and `ssh-login.png`.

## Problems I hit
- **`show interfaces trunk` showed nothing at first.** I had set the trunk on the switch, but the router port was still shut down. A trunk only shows up once the link is live. After `no shutdown` on the router's g0/0 it appeared.
- **`crypto key generate rsa` refused to run** and asked for a hostname other than "Router". I had forgotten to name the router. `hostname R1` fixed it.
- **`show ip route` gave an error on the switch.** The 2960 is a Layer 2 switch with no routing table, so I ran it on the router instead.

## What I learned
- A switch only connects devices on the same network, so separate VLANs need a router between them.
- With router-on-a-stick, each sub-interface on the trunk link acts as the gateway for one VLAN.
- ACL rules are read top to bottom, and an ACL does nothing until it is applied to an interface.
- Testing after every step with `show` commands made mistakes easy to find.


## Files
- `office-network-final.pkt`: the Packet Tracer file
- `configs/`: running configs of the router and the switch

The passwords in the configs are for testing only.
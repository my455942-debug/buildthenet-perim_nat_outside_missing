# Internet and the public portal both down after a WAN optic swap

BuildTheNet · Verified

Gi0/2 is the NAT outside again: the office is translated and the portal is published.

## Objective

The office reaches the internet and the SaaS application again · Customers reach the portal on 203.0.113.211 · Addressing and the access lists stay as designed

## Starting state

Overnight the WAN optic on SLC-RTR-EDGE Gi0/2 was replaced and the interface "re-configured from the build sheet". The link is up/up and the provider can ping 203.0.113.210, but the office has no internet and customers cannot reach the portal on 203.0.113.211. Office access to the DMZ app is unaffected. Design: ACL 120 inbound on Gi0/0 is the office egress policy (web, DNS and ping out; no SSH). ACL 130 outbound on Gi0/1 guards the DMZ (HTTPS and ping to 172.16.31.50 only). SLC-DMZ-Web is published as 203.0.113.211; the office is overloaded onto 203.0.113.210.

## Commands and actions

    SLC-RTR-EDGE# en
    SLC-RTR-EDGE# show running-config
    SLC-RTR-EDGE# show ip nat translations
    SLC-RTR-EDGE# show access-lists
    SLC-RTR-EDGE# en
    SLC-RTR-EDGE# config t
    SLC-RTR-EDGE# interface gigabitethernet0/2
    SLC-RTR-EDGE# ip nat outside
    SLC-RTR-EDGE# no sh
    SLC-RTR-EDGE# exit
    SLC-RTR-EDGE# interface gigabitethernet0/0
    SLC-RTR-EDGE# ip nat inside
    SLC-RTR-EDGE# exit
    SLC-RTR-EDGE# interface gigabitethernet0/1
    SLC-RTR-EDGE# ip nat inside
    SLC-RTR-EDGE# exit
    SLC-RTR-EDGE# no access-list 120
    SLC-RTR-EDGE# access-list 120 deny tcp any any eq 22
    SLC-RTR-EDGE# access-list 120 permit tcp any any eq 80
    SLC-RTR-EDGE# access-list 120 permit tcp any any eq 443
    SLC-RTR-EDGE# access-list 120 permit udp any any eq 53
    SLC-RTR-EDGE# access-list 120 permit tcp any any eq 53
    SLC-RTR-EDGE# access-list 120 permit icmp any any
    SLC-RTR-EDGE# access-list 120 deny ip any any
    SLC-RTR-EDGE# interface gigabitethernet0/0
    SLC-RTR-EDGE# ip access-group 120 in
    SLC-RTR-EDGE# exit
    SLC-RTR-EDGE# no access-list 130
    SLC-RTR-EDGE# access-list 130 permit tcp any host
    SLC-RTR-EDGE# access-list 130 permit tcp any host 172.16.31.50 eq 443
    SLC-RTR-EDGE# access-list 130 permit icmp any host 172.16.31.50
    SLC-RTR-EDGE# access-list 130 deny ip any any
    SLC-RTR-EDGE# interface gigabitethernet0/1
    SLC-RTR-EDGE# ip access-group 130 out
    SLC-RTR-EDGE# exit
    SLC-RTR-EDGE# end
    SLC-RTR-EDGE# write memory
    SLC-Office-PC-1# ping 203.0.113.211
    SLC-ISP-Gateway# ping 203.0.113.211

## Final verified state

Gi0/2 is the NAT outside again: the office is translated and the portal is published.

Skills practiced — Incident response, WAN, NAT

1760 s · 70 XP · 1 day streak

https://www.buildthenet.io/live

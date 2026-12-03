# Week 1 — Local enterprise network configuration

The Week 1 plan proposed a shared host-only lab subnet. August endpoint documentation records an isolated VirtualBox internal network with Windows and Ubuntu on 192.168.10.0/24, no default gateway, and failed internet pings. September evidence records initial route/interface failures followed by successful lab ICMP and reconnaissance. December settings show a changed topology:

| VM | Adapter 1 | Adapter 2 |
|---|---|---|
| Windows | Host-only | NAT |
| Ubuntu | NatNetwork | Host-only |
| Kali | NatNetwork | Disabled |

Ubuntu's December NAT interface is 10.0.2.5/24 via DHCP, with default gateway 10.0.2.1; host-only interface has no recorded IPv4. Local-only SSH forwarding was used for file transfer to the Windows host. SSH authentication and SCP completed. September logs show failed attempts from Kali reaching Ubuntu. The Week 4 report shows 4/4 and 2/2 ICMP replies in its historical topology, host discovery and service enumeration. A complete all-pairs Week 1 ping matrix is not present in supplied records; no claim is made that all three currently share one reachable network.

Sources: Week 1 plan Task 2; Week 2 endpoint report; Week 4 evidence report pp. 3–4, 6–8; December configuration and transfer output.

Evidence status: retrospective documentation from the supplied records; no new tests were performed. Historical observations are not a claim about current connectivity.

# Lab IP address plan and observed changes

| Device | Week 1 proposed | August documented | September/December evidence |
|---|---|---|---|
| Windows workstation | 192.168.10.10 | 192.168.10.10/24 | Current guest IPv4 not captured |
| Ubuntu web server | 192.168.10.20 | 192.168.10.20/24 | Later 10.0.2.5/24, directly verified Dec 3 |
| Kali test VM | 192.168.10.30 | Not captured in endpoint report | 10.0.2.6 source in September SSH log; current guest IP not verified |
| pfSense | 192.168.10.1 | Not verified here | Team-owned |
| SOC manager | 192.168.10.40 | Not verified here | Secure overlay address withheld |

The earlier proposed plan is not the same as the later deployed configuration. September 2 evidence also identifies an Ubuntu SSH/web target at 192.168.10.10; this is a different recorded configuration from August and must not be interpreted as simultaneous assignment to Windows. December Ubuntu gateway: 10.0.2.1. No live VPN identifiers or MACs are included.

Sources: Week 1 plan Task 2; Week 2 endpoint report; Week 4 final evidence report pp. 3–4; December SSH output.

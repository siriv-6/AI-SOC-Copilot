# SOC-Ubuntu-Web — Week 1 VM setup

Role: web/application server. Ubuntu Server 24.04.4 LTS, x86-64; 2 vCPU, 2048 MiB RAM, 30720 MiB virtual disk. Hostname: soc-ubuntu-web. Latest recorded state: running (3 Dec 2026). Latest network: NAT Network on enp0s3, host-only on enp0s8 (IPv6 link-local only). Virtual NIC identifiers omitted in public copy.

## Setup and validation
The July report documents installation from Ubuntu Server ISO, guided LVM storage, package setup (net-tools, curl, wget, git, openssh-server), and enabling SSH. It records SSH active and an internet ping with 3/4 replies. Initial IP was 10.0.2.15/24. August endpoint documentation records 192.168.10.20/24 on the internal network; December output records 10.0.2.5/24 via DHCP and gateway 10.0.2.1. `hostnamectl`, `ip addr`, `ip route` and service status were used for verification. On 3 Dec, SSH and wazuh-agent both reported active; kernel 6.8.0-138-generic. Local agent activity alone is not manager connectivity.

Sources: Week 1 Task 1 VM Setup Documentation, section 2; Week 2 endpoint preparation; December VirtualBox and SSH output.

Evidence status: retrospective documentation from the supplied records; no new tests were performed. Historical observations are not a claim about current connectivity.

# SOC-Kali-Attacker — Week 1 VM setup

Role: authorized isolated-lab security testing. Kali Rolling 2025.2 x64 prebuilt VirtualBox image; VirtualBox guest type Debian (64-bit). 2 vCPU, 4096 MiB RAM, 82015 MiB virtual disk (approximately 80 GiB). Historical hostname: kali. Current VM state in December inventory: paused. NIC 1 attached to NatNetwork; second NIC disabled. MAC omitted for public publication.

## Setup and verification
The July report records importing/renaming the prebuilt VM, configuring CPU/RAM, checking the disk, updating packages, and verifying Nmap 7.95, Hydra 9.5, Nikto 2.5.0 and hping3 3.0.0-alpha-2. Some non-essential packages failed to fetch from mirrors. Historical IP was 10.0.2.15/24; later lab records identify 10.0.2.6 as the source of SSH failures. Current Kali guest IP not directly captured. The July report states no attack simulation was performed during setup.

Sources: Week 1 Task 1 VM Setup Documentation, section 1; December VirtualBox inventory; September SSH logs shown during December upload.

Evidence status: retrospective documentation from the supplied records; no new tests were performed. Historical observations are not a claim about current connectivity.

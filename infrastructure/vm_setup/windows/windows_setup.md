# SOC-Windows10 — Week 1 VM setup

Role: employee workstation. VirtualBox guest type: Windows 10 (64-bit). Configured hardware: 2 vCPU, 4096 MiB RAM, 51200 MiB virtual disk. Latest recorded VM state (3 Dec 2026): saved. Network adapters: host-only and NAT.

## Setup history
The 31 July VM report records ISO attachment and an unattended installation failure involving the ProductKey setting. Manual installation with unattended setup skipped was the planned recovery. The 23 August endpoint report subsequently confirms a working Windows guest, with Security and System logs and file creation verified. The historical hostname and MAC are omitted from this public version; the VM name is used as its label. Historical IP: 192.168.10.10/24 (internal network); current guest IP not captured.

## Verification
`hostname`, `ipconfig`, `getmac`, Event Viewer. The current VirtualBox hardware settings were retrieved with `VBoxManage showvminfo`. No new Windows guest verification was performed in December.

Sources: Week 1 Task 1 VM Setup Documentation, section 3; Week 2 endpoint preparation, sections 1 and 4–5; 3 Dec VirtualBox inventory.

Evidence status: retrospective documentation from the supplied records; no new tests were performed. Historical observations are not a claim about current connectivity.

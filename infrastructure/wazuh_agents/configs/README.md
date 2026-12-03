# Ubuntu Wazuh Configuration

## Environment
- Endpoint: SOC-Ubuntu-Web
- OS: Ubuntu 24.04.4 LTS
- Wazuh Agent: 4.14.7-1
- Verification Date: 2026-12-03

## Verified Configuration
- Journald monitoring
- Active response log monitoring
- Package installation log monitoring
- Disk usage monitoring
- Listening port monitoring
- Login history monitoring

## Integration Status
- Agent installed and service running.
- Last verified manager connection: Disconnected.
- Tailscale reconnection not yet verified.

## Usage
The accompanying XML contains selected reusable
log collection settings from the deployed agent.
Merge the required blocks into the existing agent
configuration after checking for duplicates.

This is not a complete ossec.conf replacement.
Private manager addresses and credentials are excluded.
Manager-side alert delivery remains unverified.

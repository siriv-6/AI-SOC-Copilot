# Screenshot evidence addendum — 19 September 2026

This addendum supplements the existing Week 1–5 documentation; it does not replace it. The screenshots show authorized local lab activities. The capture date is derived from the supplied filenames and visible timestamps where available. These are historical observations, not a fresh test run. Lab-only private IP addresses are retained to correlate evidence; selected machine identifiers are masked or cropped. Originals remain with the contributor.

## Evidence index

| File | Original screenshot | Observation / handling |
|---|---|---|
| [ubuntu_nat_network.png](ubuntu_nat_network.png) | Screenshot 2026-09-19 131905.webp | VirtualBox NAT Network adapter; MAC field masked. |
| [kali_ubuntu_ping.png](kali_ubuntu_ping.png) | Screenshot 2026-09-19 132830.webp | DHCP address and ping output; top portion with connection UUIDs excluded. |
| [SC-01_network_and_service_scan.png](SC-01_network_and_service_scan.png) | Screenshot 2026-09-19 134317.webp | Nmap results; MAC address values masked. |
| [SC-02_http_and_nikto.png](SC-02_http_and_nikto.png) | Screenshot 2026-09-19 134959.webp | HTTP response and completed Nikto scan; unrelated post-scan update prompt excluded. |
| [SC-03_ubuntu_auth_log.png](SC-03_ubuntu_auth_log.png) | Screenshot 2026-09-19 135543.png | Three original failed-password entries visible; personal shell username and sudo prompt masked. Crop excludes unrelated sudo command audit line. |
| [ubuntu_wazuh_log_collection.png](ubuntu_wazuh_log_collection.png) | Screenshot 2026-09-19 135543.png | Visible localfile excerpts for journald, active responses and dpkg logs; not a full agent configuration or evidence of delivery. |
| [SC-04_windows_spooler_restart.png](SC-04_windows_spooler_restart.png) | Screenshot 2026-09-19 140714.webp | Print Spooler running before and after restart. |
| [windows_system_events.png](windows_system_events.png) | Screenshot 2026-09-19 140954.webp | Event Viewer System channel showing 1,808 events and selected TPM-WMI event 1801; lower computer identifier and device hash excluded. Not evidence of a specific Spooler event. |
| [windows_event_viewer_channels.png](windows_event_viewer_channels.png) | Screenshot 2026-09-19 140834.webp | Recently viewed Security and System channels; no specific Security event established. |

## Machine-readable handoff

- [Scenario execution metadata](scenario_execution_metadata.json) records observed results, not Wazuh detections.
- [SSH endpoint records (JSON)](../../data/endpoint_events/ssh_failed_password_2026-09-19.json) and [text transcription](../../data/endpoint_events/ssh_failed_password_2026-09-19.transcribed.txt) contain the three screenshot-visible authentication failures. They are transcriptions, not the original log file or a Wazuh API payload.

## Remaining integration evidence

The central Wazuh manager alert export (including original alert ID, rule and severity), matching Windows event for the Spooler action, backend API request/response and dashboard incident evidence are not established by these images. The earlier synthetic fixtures remain separate. Recover the saved Nmap/Nikto output files from Kali if available, and obtain retained genuine alert records from the manager owner. Do not infer a detection solely from a scan or a local event.

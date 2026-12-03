# Week 3 — recovered scanner outputs

Recovered from the supplied Kali archive `soc-original-tests.tar.gz`. These are sanitized copies of original Nmap and Nikto outputs, not rerun tests. MAC addresses and ETag attribute values are masked; private lab IPs, tool output, filenames and displayed timestamps are retained. The unmodified originals remain in the source archive; source SHA-256 hashes are in `observations.json`.

The JSON observations summarize the source outputs for machine-readable reference; they are not manager alerts or a validated backend payload. Scanner findings are not proof of exploitation. Nmap OS detection is an estimate. The Nikto files do not contain final request counts or timestamps. Manager receipt and dashboard processing require separate evidence.

- `test-001-network-discovery.txt`
- `test-002-service-scan.txt`
- `test-003-nikto.txt`

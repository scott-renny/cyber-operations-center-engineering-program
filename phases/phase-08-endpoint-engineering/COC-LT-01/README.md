# COC-LT-01 — Phase 8 Endpoint Record

> **Asset:** COC-LT-01  
> **Platform:** Windows 11 Home  
> **Status:** Phase 8 baseline complete  
> **Evidence classification:** Sanitized public record

## Role

COC-LT-01 is a roaming administrative and analysis endpoint. Its baseline assumes that the device may operate on trusted home networks and untrusted external networks.

## Control summary

| Domain | Implemented outcome |
|---|---|
| Platform trust | TPM 2.0 and Secure Boot verified |
| Local authentication | Windows Hello PIN configured |
| Endpoint protection | Defender controls reviewed and enabled |
| Network access | Split and full WireGuard profiles validated |
| Untrusted networks | Full tunnel, controlled DNS, and kill switch |
| Monitoring | Wazuh agent and real-time FIM validated |
| Browser | Firefox privacy and security baseline applied |
| Identity | Hardware key enrolled for Microsoft and Bitwarden |
| Exposure | Public HTTP/HTTPS rules removed; remote administration requires VPN |

## Documentation map

1. [Endpoint hardening](01-endpoint-hardening.md)
2. [WireGuard](02-wireguard.md)
3. [Windows security](03-windows-security.md)
4. [Wazuh agent](04-wazuh-agent.md)
5. [Browser hardening](05-browser-hardening.md)
6. [Identity security](06-identity-security.md)
7. [Firewall changes](07-firewall.md)
8. [Validation results](08-validation.md)
9. [Phase completion report](PHASE-08-COMPLETION.md)

## Publication note

Live addresses, keys, endpoints, account identifiers, recovery codes, device identifiers, and raw screenshots are intentionally excluded.

## December 12, 2026 maintenance

The laptop is now DARKSTAR-LT-01. Windows rename and reboot passed; workgroup membership was unchanged. The overlay name initially gained a numeric suffix; the administration console corrected it after the CLI setting did not. Network identity was preserved and peer connectivity passed. Docker was initially stopped, not a demonstrated rename failure. Starting Desktop restored engine access; hello-world passed before and after the upgrade from 4.101.0 to 4.102.0. Engine 29.10.1, Compose 5.8.1 and the running WSL 2 backend were observed. Floci image retained; application not exercised.

A noninteractive SSH test failed with public-key denial. The existing encrypted key required a passphrase; interactive authentication passed over LAN and the private overlay without changing keys or server policy. MAIN-01 was offline; its previously configured vault-backed identity requires a fresh validation. No full endpoint audit or restore test was performed. Historical Phase 8 evidence remains unchanged.

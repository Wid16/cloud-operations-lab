# Lab evidence

These 23 screenshots document the GNS3 lab during pre-backup acceptance and archive preparation on 12 December 2026. Crops and opaque masks remove private details without changing the shown test results. Lab-only addresses and node labels remain where they explain the result. This is historical evidence, not a check of the current topology or of post-backup restoration.

After testing, I corrected two typos (`Hlaman`, `Cloud Operation Lab`) and two malformed `<meta>` attributes in the 502 page. The screenshots show the versions that were tested; the repository files contain the corrected text and markup, which were not retested in the lab.

## 01 · Networking

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| N1 | [01-router-to-service-vlan.png](01-networking/01-router-to-service-vlan.png) | `image(20261212-045412).png` | R1 received four replies from SRV1 at `10.77.30.10`, with zero packet loss. |
| N1 | [02-pre-firewall-inter-vlan-routing.png](01-networking/02-pre-firewall-inter-vlan-routing.png) | `image(20261212-071705).png` | Before firewall enforcement, PC1 reached its gateway, PC2 in VLAN 20, and SRV1 in VLAN 30. |

The portfolio supplies a diagram derived from the saved GNS3 project rather than a standalone raw topology screenshot. The pings above show reachability, not interface or routing-table state. The validation document cites the separate original routing/interface checkpoint, `image(20261212-052841).png`, which is not included in this curated set.

## 02 · Network services

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| N2 | [01-kea-dhcp-leases.png](02-network-services/01-kea-dhcp-leases.png) | `image(20261212-071509).png` | Kea's lease table records PC1 at `10.77.10.10`, PC2 at `10.77.20.10`, and PC3 at `10.77.20.100`. The lab configuration reserves the first two; PC3 received a dynamic lease. |
| N3 | [02-dns-udp-and-tcp.png](02-network-services/02-dns-udp-and-tcp.png) | `image(20261212-122922).png` | Direct queries to SRV1 returned `web.lab.test` → `10.77.30.10` over both UDP and TCP. |
| N3 | [03-dns-nxdomain.png](02-network-services/03-dns-nxdomain.png) | `image(20261212-122946).png` | SRV1 returned `NXDOMAIN` with zero answers for an unknown name in `lab.test`. |

## 03 · Security

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| S1 | [01-cross-vlan-icmp-denied.png](03-security/01-cross-vlan-icmp-denied.png) | `image(20261212-131235).png` | PC1 sent five ICMP echo requests to PC2; all timed out with firewall policy loaded. |
| S1 | [02-firewall-drop-counters.png](03-security/02-firewall-drop-counters.png) | `image(20261212-131204).png` | The dedicated PC1 → PC2 drop rule increased from zero to five packets and 420 bytes during the probe. |
| S2 | [03-ssh-public-key-accepted.png](03-security/03-ssh-public-key-accepted.png) | `image(20261212-112034).png` | The SRV1 SSH log records acceptance of an ED25519 public key from R1. |
| S2 | [04-ssh-password-only-denied.png](03-security/04-ssh-password-only-denied.png) | `image(20261212-113857).png` | With public-key authentication disabled on the client for these tests, password-only attempts in both directions returned `Permission denied (publickey)`. |

## 04 · Containerization

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| A1 | [01-compose-service-status.png](04-containerization/01-compose-service-status.png) | `image(20261212-134904).png` | `proxy` and `web` are up. Only the proxy publishes a host port, `10.77.30.10:80`; an unqualified `80/tcp` entry for `web` does not indicate a host binding. |
| A2 | [02-selective-backend-rebuild.png](04-containerization/02-selective-backend-rebuild.png) | `image(20261212-144322).png` | Compose recreated only the rebuilt `web` service. The proxy remained up, passed its NGINX config check, and was reloaded. |
| A1, A2 | [03-http-200-version-two.png](04-containerization/03-http-200-version-two.png) | `image(20261212-144408).png` | A request to `web.lab.test` returned HTTP 200 and the v2 build marker after the backend upgrade. |

## 05 · Troubleshooting

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| A1 | [01-custom-http-404.png](05-troubleshooting/01-custom-http-404.png) | `image(20261212-144435).png` | A nonexistent path returned HTTP 404 with the lab's custom page. |
| A3 | [02-custom-http-502.png](05-troubleshooting/02-custom-http-502.png) | `image(20261212-141955).png` | The controlled wrong-port test returned HTTP 502 with the lab's custom error page. |
| A3 | [03-proxy-upstream-connection-refused.png](05-troubleshooting/03-proxy-upstream-connection-refused.png) | `image(20261212-142136).png` | The NGINX error log records a refused connection on upstream port 8081, explaining the 502. |
| A3 | [04-http-504-backend-stopped.png](05-troubleshooting/04-http-504-backend-stopped.png) | `image(20261212-142856).png` | The controlled backend-stop test returned the default HTTP 504 page, not the custom 502 page. |
| A2, A3 | [05-http-200-after-recovery.png](05-troubleshooting/05-http-200-after-recovery.png) | `image(20261212-143351).png` | After the backend restarted, the proxy returned HTTP 200 and the v1 build marker. This also shows the version before the v2 upgrade. |

## 06 · Operational validation

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| O1 | [01-services-after-reboot.png](06-operational-validation/01-services-after-reboot.png) | `image(20261212-145833).png` | After reboot, Docker, dnsmasq, and systemd-resolved were active; both containers were up and passed NGINX configuration checks. |
| O1, A1 | [02-http-after-reboot.png](06-operational-validation/02-http-after-reboot.png) | `image(20261212-150058).png` | After reboot, R1 received HTTP 200 with the v2 build marker and the custom HTTP 404 for a missing path. |
| O1, S1, N3 | [03-client-tcp-policy-after-reboot.png](06-operational-validation/03-client-tcp-policy-after-reboot.png) | `image(20261212-150532).png` | PC1 and PC2 resolved `web.lab.test`. Their explicit TCP probes connected on port 80 and timed out on port 8080. The ICMP timeouts do not contradict HTTP reachability. |

## 07 · Backup and recovery

| Test | Screenshot | Original basename | What it shows |
| --- | --- | --- | --- |
| B1 | [01-consolidated-archive-list.png](07-backup-and-recovery/01-consolidated-archive-list.png) | `image(20261212-161212).png` | SRV1 held three `.tar.gz` archives and their three per-file SHA-256 sidecars. This listing predates the combined manifest. |
| B2 | [02-linux-router-archive-checksum.png](07-backup-and-recovery/02-linux-router-archive-checksum.png) | `image(20261212-154159).png` | Linux `sha256sum -c` reported `OK` for the R1 configuration archive. |
| B2 | [03-linux-server-and-app-checksums.png](07-backup-and-recovery/03-linux-server-and-app-checksums.png) | `image(20261212-155751).png` | Linux `sha256sum -c` reported `OK` for the SRV1 configuration and v2 application archives. |

## Verified in the recorded text; no screenshot

- **B2 — Windows transfer integrity.** Windows `Get-FileHash` matched the recorded `SHA256SUMS` manifest for all three archives. The captured results were:
  ```text
  cloud-app-v2-2026-12-12.tar.gz : OK
  r1-config-2026-12-12.tar.gz : OK
  srv1-config-2026-12-12.tar.gz : OK
  ```
  The Linux screenshots do not show this Windows check. The match verifies transfer integrity, not authenticity, a full VM backup, or a tested restore.

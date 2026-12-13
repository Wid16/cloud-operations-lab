# Backup and recovery

The lab's three configuration and application archives were copied to Windows; all three matched the source SHA-256 manifest. These files preserve selected settings and application source. They are not VM images, a portable GNS3 project, or proof of a successful restore. The existing lab's return from the temporary transfer network was deferred.

## Completed backup

| Archive | Contents | Windows verification |
| --- | --- | --- |
| `r1-config-2026-12-12.tar.gz` | R1 Netplan, forwarding sysctl, Kea, nftables and SSH daemon configuration | `OK` |
| `srv1-config-2026-12-12.tar.gz` | SRV1 Netplan, dnsmasq and SSH daemon configuration | `OK` |
| `cloud-app-v2-2026-12-12.tar.gz` | `cloudlab/` Compose project, NGINX configuration, v2 site and custom error pages, including earlier backup copies | `OK` |

There were **seven transferred files**: the three archives, one `.sha256` sidecar per archive, and a combined `SHA256SUMS` manifest. The actual application archive prefix is `cloud-app`, not `cloudlab-app`. Historical Netplan/cloud-init files and `.bak` copies in the private set are not an approved restore list. SSH private keys were not selected. The archive set does not supply installable guest images, Docker images, or a confirmed export of the GNS3 topology and VPCS startup scripts.

### Consolidation and verification

Each guest generated checksums for its own archives. R1 sent its archive **and** sidecar to SRV1 over the existing lab SSH connection. On SRV1, I combined the sidecars and verified all three archives at the staging point:

```bash
# SRV1: run in the private staging directory that contains the seven-file set
cat r1-config-2026-12-12.sha256 srv1-config-2026-12-12.sha256 cloud-app-v2-2026-12-12.sha256 > SHA256SUMS
sha256sum -c SHA256SUMS
```

Windows SCP later reported all seven files at 100%. Windows PowerShell used `Get-FileHash -Algorithm SHA256` for each archive and compared its result with the corresponding manifest entry; the three `OK` results in the table came from terminal text, not a screenshot. To validate a retained copy, work in a private directory containing the archives and a trusted copy of the manifest. Confirm all three expected names are present and stop on a missing file or mismatch. Matching hashes show byte equality to the manifest; because it is unsigned and traveled with the archives, it does not authenticate the backup against tampering or prove the contents can be restored.

**Evidence:** [Evidence index](../evidence/README.md), original suffix `20261212-161212` (staging before combined manifest), recorded SCP completion and Windows checksum output (text). See [validation](validation.md) for B1 and B2.

### Temporary NAT and SSH jump

The Windows host could not connect to SRV1 on its isolated VLAN. I first consolidated everything on SRV1, then disconnected SRV1 from SW1 and attached it temporarily to the GNS3 NAT network. With `dhclient` unavailable, a runtime Netplan override under `/run/netplan` enabled DHCP on `ens3` without changing the permanent Netplan file. SRV1 retained its static lab address and gained a NAT lease. The old default route still had precedence, but traffic on the directly connected NAT subnet did not require that default route.

```text
Windows OpenSSH client ── SSH ──> GNS3 VM ── TCP to SSH on NAT subnet ──> SRV1
                                 jump host                            archive source
```

Windows could reach the jump host's SSH socket; the jump host could reach SRV1's SSH socket on the NAT subnet. `ProxyJump` (`scp -J`) used the VM to open a TCP connection to SRV1 while Windows authenticated to SRV1 with its dedicated identity and downloaded the staging directory. No new VMware adapter, public port forwarding, or SSH agent forwarding was needed. The dedicated passphrase-protected private key never left Windows. Manual entry of the public key produced mismatched fingerprints, so I copied the public-key file through the GNS3 VM and authorized it on SRV1. The copy succeeded without enabling password authentication on SRV1. Independent comparison of host fingerprints with trusted console readings was not recorded; verify both SSH host identities before reusing the pattern.

### Keep these artifacts private

- Restrict archive, manifest and extracted-file access. Keep an independent, access-controlled copy and protect it at rest; this is a recommendation, not a second backup claimed here.
- Never publish raw archives, extracted originals, key files, VM disks, private host paths, or unreviewed screenshots. A portfolio copy should include only individually reviewed and sanitized files.
- Grant temporary access only for the transfer. Revoke only that authorization afterward, preserving existing lab access; verify revocation and remove leftover public-key copies from the jump and target guests. Do not weaken SSH policy to get a backup out.

## Resume the existing lab (deferred)

The temporary Netplan override and SRV1's temporary public-key file were removed. SRV1 showed its static lab addressing and route; dnsmasq, Docker and `ssh.socket` were active. The gateway probe returned `Destination Host Unreachable` and the temporary Windows authorization was still listed. The actual link state was not verified. The source is original screenshot `20261212-175302`; see the [evidence notes](../evidence/README.md) for evidence handling. These results are not a successful restoration.

When authorized to resume, use the guest console so losing SSH does not interrupt recovery:

1. In SRV1's SSH authorization file, identify the temporary entry by its label and known fingerprint. Remove only that entry, retain the R1 authorization, and verify the remaining fingerprints with `ssh-keygen -lf ~/.ssh/authorized_keys`. Check for and remove any public-key copy still staged on the jump host. The earlier end-anchored edit did not remove the entry; a line-ending mismatch is possible, not proven.
2. In GNS3, inspect the actual wiring. With SRV1 stopped, restore its link to **SW1 port 2, access VLAN 30** if necessary, remove any remaining temporary NAT link, and bring up SW1, R1 and SRV1. Do not rewrite the permanent Netplan file just because the prior probe failed.
3. On SRV1 check `ip -4 -br addr`, `ip route`, and `ip neigh show dev ens3`. If the gateway neighbor does not resolve after a probe, check link state, SW1 port mode, and R1's VLAN 30 interface. A working VLAN 30 path need not answer ping: the final R1 input policy allows SSH from SRV1, not new ICMP echo requests from VLAN 30. Confirm reachability with resolved neighbor state and a fresh authorized SRV1→R1 SSH login; use DNS/HTTP tests for their own paths.
4. On SRV1, run `systemctl is-active dnsmasq docker ssh.socket` and `cd ~/cloudlab && sudo docker compose ps`. The earlier unprivileged Compose command failed on Docker socket permissions; that is not proof that Docker or the app stopped.
5. Repeat the [validation matrix](validation.md) checks for routing/link state, DHCP, DNS, firewall, SSH and application response under the final policy. From R1 verify HTTP 200/v2 and custom 404; from clients verify TCP/80 connects and TCP/8080 does not. Record fresh outcomes under O2 rather than reusing O1 reboot evidence.

## Restore onto replacement guests (proposed, not tested)

1. **Prepare an isolated restore target.** Recreate the switch port assignments and provision compatible Ubuntu guests, interfaces and required packages. Use a separate project so duplicate lab addressing cannot reach the original. Preserve console access and a rollback copy of each target's pre-change configuration. Arrange trusted access to the pinned NGINX base image or a separately retained Docker image export; the application archive alone cannot recreate the app on a clean, disconnected host.
2. **Verify and inspect.** Check all three archives against a trusted manifest, list members with `tar -tzf`, and extract into restricted staging directories, not over `/` or a running deployment. Compare files against the expected inventory. Do not reapply old `.bak` files, obsolete generated settings, or temporary NAT configuration by default.
3. **Apply role-specific configuration deliberately.** Install only reviewed files with appropriate ownership and mode. Verify Netplan's effective merged settings and validate before applying at the console. Bring up forwarding and Kea on R1, validate the firewall before loading it on R1 only, and validate DNS binding on SRV1. Inspect or re-enroll trusted SSH user authorizations separately; verify host identities and a fresh key login with console access available. Do not rely on guest usernames or generated host keys being the same on replacements.
4. **Recreate and prove the app.** With the base image available, stage the v2 project on SRV1, validate Compose, build the backend and start both services. Check NGINX syntax and verify the HTTP status and body. Repeat the network/service matrix under the final policy, then reboot the replacements and repeat persistence checks. If any required check fails, stop and preserve the original lab and the backup set while diagnosing the failure.

The pre-transfer reboot, offline container recreation and matching archive hashes are useful inputs to this plan, not substitutes for a clean restore drill. No portable project import, complete VM restore, or recovery time was measured.

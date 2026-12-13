# Troubleshooting case studies

These incidents occurred in the GNS3 lab. Most were resolved before backup; the final case records an incomplete recovery after the transfer. The two upstream faults were deliberate tests, not current outages. The commands below are diagnostic references; do not reintroduce faults to follow the narrative.

Screenshot suffixes refer to original `20261212-HHMMSS` filenames. See the [evidence index](../evidence/README.md) for the package's evidence and [validation](validation.md) for acceptance criteria. Run Linux commands on the guest indicated and start Compose diagnostics from `~/cloudlab` on SRV1.

## 1. Routing: a self-ping masked a client configuration error

- **Symptom:** A PC2 ping appeared to prove connectivity to PC1 even though PC2 had been assigned PC1's address and gateway.
- **Diagnostics:** On VPCS, use `show ip` before interpreting a ping. On R1 use `ip -d link show type vlan`, `ip route`, `sudo netplan get` and `sysctl net.ipv4.ip_forward` to separate interface, route and forwarding state.
- **Finding:** PC2 pinged its own address; the reply was not routed. Once PC2's address was corrected, both clients could reach their own gateways, but routed traffic timed out while forwarding was disabled. The correct connected routes were already present.
- **Resolution:** Assign PC2 to its own subnet and gateway, enable IPv4 forwarding on R1 and persist it in `/etc/sysctl.d/99-lab-routing.conf`.
- **Validation and evidence:** Routed tests passed before the firewall was applied. After reboot R1 still showed forwarding enabled, all connected routes, and successful probes from PC1 to its gateway, PC2 and SRV1. N1; `051406`, `051416`, `051904`, `052841`.
- **Lesson:** A successful gateway or self-ping does not prove forwarding. Verify source addressing and a genuinely off-subnet destination.

## 2. Kea DHCP: syntax errors and a lost client lease

- **Symptom:** Kea initially rejected the edited configuration. Later, after a break, gateway and same-VLAN tests failed even though the firewall should not block both paths.
- **Diagnostics:** On R1 run `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf`, `systemctl status kea-dhcp4-server --no-pager`, and `sudo journalctl -u kea-dhcp4-server --no-pager`; look for `DHCP4_LEASE_ALLOC` and cross-check the lease CSV in `/var/lib/kea/`. On each VPCS use `show ip`, then `dhcp` if its address is missing.
- **Finding:** The parser errors included a missing comma before `data`, mismatched brackets/braces, and the invalid option name `domain-name-server`. The later incident showed PC3 had no usable IPv4 address. A lease expiry or node restart was suspected, but the cause of the lost address was not established.
- **Resolution:** Fix the syntax and use `domain-name-servers`; validate before enabling Kea. For the later incident, reacquire leases on the clients without changing VLAN or firewall settings.
- **Validation and evidence:** The configuration test exited 0. Reservations for PC1 and PC2 and a dynamic PC3 lease were confirmed by client state and Kea logs/CSV. All three acquired leases again with nftables active. N2; `070506`, `071028`, `071336`, `071509`, `100255`.
- **Lesson:** A parser can flag the token after the real error; inspect the preceding line. Before debugging a policy change, establish that clients still have valid addresses.

## 3. nftables: a syntactically valid rule matched the wrong interface

- **Symptom:** The first R1 ruleset did not parse. After syntax fixes, the VLAN 20 TCP DNS rule still specified the wrong ingress interface.
- **Diagnostics:** On R1 run `sudo nft -c -f /etc/nftables.conf` before loading and `sudo nft list chain ip filter forward` after loading. Check rule direction and source/destination matches against the intended traffic, not just the service status.
- **Finding:** Gateway ICMP rules lacked `icmp` before `type echo-request`; another rule used `iif name` instead of `iifname`. The parser could not detect the later logical error: `vlan30` was legal syntax but wrong for a VLAN 20 client's ingress.
- **Resolution:** Fix the invalid tokens and change the VLAN 20 TCP DNS rule's ingress to `vlan20`; validate, reload nftables and inspect the live ruleset.
- **Validation and evidence:** Client gateways and PC3→PC2 remained reachable; the tested routed ICMP was blocked. The dedicated PC1→PC2 drop counter rose by **5 packets / 420 bytes** after five probes without reload. DNS rule presence was inspected, but the explicit TCP DNS query from R1 did not exercise the client forward chain. S1 and N4; `074616`, `075412`, `100255`, `131204`, `131235`.
- **Lesson:** Validate syntax, then match policy with observed traffic. Same-VLAN traffic does not cross R1; expected ICMP denial to SRV1 does not mean DNS or HTTP is down. Compare counter deltas without reloading between measurements.

## 4. DNS: dnsmasq collided with the existing resolver

- **Symptom:** dnsmasq failed to create a port 53 listener during preparation.
- **Diagnostics:** On SRV1 run `sudo ss -luntp '( sport = :53 )'`, `sudo dnsmasq --test` and `sudo journalctl -u dnsmasq -n 15 --no-pager`. On R1 compare direct UDP/TCP queries against the configured lab DNS endpoint (`dig` and `dig +tcp`) with `resolvectl query web.lab.test` or `getent ahostsv4 web.lab.test` through the normal resolver.
- **Finding:** systemd-resolved already occupied TCP and UDP 53 on loopback; dnsmasq's initial listener conflicted. Later socket output showed both daemons could coexist when bound to different addresses. A startup helper warning about the loopback link did not prevent the DNS service from functioning.
- **Resolution:** Bind dnsmasq specifically to SRV1's lab address using `listen-address` and `bind-interfaces`. Keep systemd-resolved and `/etc/resolv.conf` intact. Configure R1's normal resolver via Netplan on VLAN 30.
- **Validation and evidence:** Both TCP and UDP listeners remained available, and R1 obtained the expected A record and NXDOMAIN for a nonexistent name. All three VPCS clients resolved the hostname; subsequent ICMP timeouts matched policy. N3; `121139`, `121235`, `122922`, `122946`, `124331`, `124939`.
- **Lesson:** Identify the owning process and bind address before disabling a resolver. Listening, answering a direct query and serving the client's normal lookup path are different checks.

## 5. SSH: the wrong source and identity made logins misleading

- **Symptom:** Plain SSH used password authentication instead of the custom identity. A later failed login was actually an attempt from SRV1 to itself.
- **Diagnostics:** On the client run `hostname` and `whoami` separately. For a fresh login explicitly select the intended identity with `-i` and `-o IdentitiesOnly=yes`. On the target use `sudo sshd -t`, `sudo sshd -T` and `sudo journalctl -u ssh --no-pager` to inspect syntax, effective policy and `Accepted publickey` entries.
- **Finding:** The source prompt revealed the wrong console; plain SSH also had not selected the custom-named key. Successful authentication from the correct machine and the server logs confirmed public-key use.
- **Resolution:** Exit the unintended session, use the intended source and explicitly select its identity. Verify a fresh key login before disabling passwords and keyboard-interactive authentication; keep the console available during hardening.
- **Validation and evidence:** Fresh key logins worked both ways, password-only tests were rejected, and SCP transferred the test file. I compared the file hashes and they matched; I did not record the exact strings. S2; `110855`, `111649`, `111715`, `111944`, `112034`, `113857`, `115905`.
- **Lesson:** A timeout, authentication rejection, and local key passphrase prompt all mean different things. Verify SSH host trust separately from user authentication.

## 6. HTTP: a default 404 was not the expected custom page

- **Symptom:** The initial missing-path response returned HTTP 404 with default NGINX HTML rather than the lab page. A separate attempt from SRV1 failed name resolution; R1 could resolve the lab hostname.
- **Diagnostics:** On R1 run `curl -i --max-time 8 http://web.lab.test/` and `curl -i --max-time 8 http://web.lab.test/tidak-ada` to inspect status and body. On SRV1 use `sudo docker compose exec web nginx -T` to compare effective configuration and deployed assets with the source tree.
- **Finding:** The status was initially correct but the body was not. The exact change that restored the custom page was not recorded, so the root cause is unconfirmed.
- **Resolution:** Use R1, the configured DNS client, for hostname-based acceptance. For a recurrence, compare the effective backend config and image contents with `web/default.conf` and `web/site/404.html`; rebuild and recreate if the files copied into the image are stale. This diagnostic path is not a claim that a particular rebuild fixed the original incident.
- **Validation and evidence:** The custom body was observed on recovery and after the v2 build. A1 and A2; `140221`, `144408`, `144435`.
- **Lesson:** Check response content as well as status. A VPCS TCP connect does not prove that a valid HTTP request reached the app.

## 7. Controlled 502: proxy upstream port mismatch

- **Symptom:** After a deliberate upstream port change from 8080 to 8081, R1 received the custom HTTP 502 page although both containers were up.
- **Diagnostics:** On SRV1 run `sudo docker compose ps -a`, `sudo docker compose exec proxy nginx -t`, `sudo docker compose exec web netstat -lnt` and `sudo docker compose logs --tail 30 proxy`. On R1 use `curl -i --max-time 8 http://web.lab.test/` to check the response.
- **Finding:** The proxy log recorded `Connection refused` on port 8081; the backend listened on 8080. NGINX syntax validation passed because the wrong port was syntactically valid. One log command initially failed because it ran outside the Compose project directory.
- **Resolution:** Restore the backed-up proxy config with `web:8080`, run `nginx -t`, then reload the proxy with `sudo docker compose exec proxy nginx -s reload`. The proxy configuration is bind-mounted, so no rebuild was needed.
- **Validation and evidence:** The custom 502 and refusal were seen during the test; HTTP 200/v1 returned after rollback. A3; `141955`, `142058`, `142136`, `142411`, `142507`.
- **Lesson:** Check the upstream error and actual backend listener; an `Up` container and a passing syntax check do not prove a working application path.

## 8. Controlled 504: backend stopped while the proxy remained up

- **Symptom:** After the web container was deliberately stopped, R1 received the default HTTP 504 page.
- **Diagnostics:** On SRV1 compare `sudo docker compose ps -a` with `sudo docker compose logs --tail 30 proxy`; use the same R1 `curl -i` check to time and verify recovery.
- **Finding:** `web` exited cleanly while `proxy` remained up. The proxy log recorded a timeout while connecting to the upstream on port 8080, rather than the refusal seen in the 502 test. Only the 502 page was customized.
- **Resolution:** Start the existing backend with `sudo docker compose start web`. Its address was unchanged in this run, and no proxy reload was evidenced for this recovery.
- **Validation and evidence:** R1 received HTTP 200/v1 again after backend restart. A3; `142801`, `142856`, `142949`, `143327`, `143351`.
- **Lesson:** Use the status, log and service state together. This stopped container produced 504 in this setup; a stopped backend does not universally produce that status.

## 9. Deployment: a v2 source edit still served v1

- **Symptom:** R1 continued receiving the v1 page after the host-side site source was edited to v2.
- **Diagnostics:** Compare the HTTP body from R1 with `sudo docker compose images` and `sudo docker compose ps -a` on SRV1. Check the `COPY` instructions in the backend Dockerfile to see whether assets are built into the image or mounted at runtime.
- **Finding:** The site assets were copied into the backend image, so editing the source alone could not change the running container.
- **Resolution:** Run `sudo docker compose build web`, then `sudo docker compose up -d --no-deps web` from the Compose directory. I validated both NGINX configurations and reloaded the still-running proxy after backend recreation.
- **Validation and evidence:** The backend image and container IDs changed and R1 observed HTTP 200/v2 and the custom 404. Later local-image recreation and a pre-backup reboot retained v2. A2, A4 and O1; `143812`, `143852`, `144102`, `144322`, `144408`, `144435`, `145021`, `150058`.
- **Lesson:** Source editing, image building and replacing a container are distinct steps. A container restart alone is not an image upgrade.

## 10. Backup transfer: reachability and public-key authorization failed separately

- **Symptom:** Windows had no direct SSH path to SRV1 on the isolated VLAN. Through the temporary NAT/jump path, SSH reached SRV1 but returned `Permission denied (publickey)`.
- **Diagnostics:** On Windows use `Test-NetConnection` against the jump host's SSH port. On SRV1 inspect `ip -4 -br addr`, `ip route`, `systemctl is-active ssh.socket` and `sudo ss -lntp '( sport = :22 )'`. Compare the intended public key with fingerprints shown by `ssh-keygen -lf ~/.ssh/authorized_keys` at the SRV1 console.
- **Finding:** The public-key rejection established SSH reachability, not authorization. The manually transcribed public key had the wrong fingerprint. An inactive `ssh.service` did not mean TCP/22 was closed because `ssh.socket` was handling activation.
- **Resolution:** Copy the public-key file through the GNS3 VM instead of retyping it, authorize it on SRV1 and use `scp -J` from Windows. The private key stayed on Windows and password authentication on SRV1 remained disabled.
- **Validation and evidence:** All seven files transferred; Windows verified SHA-256 for all three archives. B1 and B2; `173929`, `174440` show key diagnosis/copy, while transfer and Windows verification are recorded as terminal text. See [backup and recovery](backup-and-recovery.md#temporary-nat-and-ssh-jump).
- **Lesson:** Verify each hop, then authentication, then file integrity. Fingerprints help identify the exact key; `ssh-keygen -lf` does not generate or change one.

## 11. Post-transfer VLAN restoration remains unresolved

- **Symptom:** After removing the temporary Netplan override, SRV1's gateway probe returned `Destination Host Unreachable`; the temporary SSH authorization was still listed.
- **Diagnostics:** The recorded console check showed the static address, static default route and active dnsmasq, Docker and SSH socket. On resumption use `ip neigh show dev ens3` and check the actual switch link, access VLAN and R1 interface before editing the network configuration. Use `sudo docker compose ps` in the project directory; the unprivileged invocation failed to access the Docker socket.
- **Finding:** The unsuccessful gateway probe and remaining authorization are confirmed. A wrong or missing link or unresolved neighbor is plausible, not proven. The final R1 policy does not permit new VLAN 30 ICMP echo requests; a successful ping is not the acceptance test for that path.
- **Resolution:** Further work was deferred. Use the [existing-lab recovery checklist](backup-and-recovery.md#resume-the-existing-lab-deferred) to reestablish the VLAN 30 link if needed, remove only the temporary authorization and verify the lab with a fresh, permitted SSH check and service probes.
- **Validation and evidence:** O2a failed at the last checkpoint; O2 is deferred, not a pass. `175302`.
- **Lesson:** Restored local settings and active daemons do not establish end-to-end recovery. Record post-transfer acceptance separately from pre-backup success.

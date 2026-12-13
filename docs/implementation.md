# Implementation

This guide records the build order and the commands used to inspect or validate the lab before backup. It links the selected repository files, not the private archive originals. Use a GNS3 console while changing networking or SSH. This is a configuration reference for an isolated lab, not an automated deployment or a verified restore procedure.

## 1. Prepare and wire the lab

Use GNS3 2.2.61 with a VMware-hosted GNS3 VM, two QEMU Ubuntu Server 24.04.4 LTS guests (R1 and SRV1), a GNS3 Ethernet switch and three VPCS 0.8.3 clients. Install Netplan, OpenSSH and the diagnostic tools on the guests; R1 also needs Kea DHCPv4, nftables, `dig` and `curl`, while SRV1 needs dnsmasq, Docker Engine, Buildx and Compose. Docker Engine 29.10.2 and Compose v5.8.1 were recorded on SRV1. Stage `nginx:1.30.8-alpine` locally on SRV1 before disconnecting provisioning NAT; the proxy uses `pull_policy: never`, and the web Dockerfile needs that base image to build offline.

Wire SW1 port 3 as an 802.1Q trunk with native VLAN 1 to R1. Wire PC1 to access port 0 (VLAN 10), PC2 to port 1 and PC3 to port 4 (both VLAN 20), and SRV1 to port 2 (VLAN 30). Verify the guest NIC is `ens3` before using the files. See the [topology diagram](../topology/network-topology.png) and [address plan](architecture.md#layer-2-and-addressing).

## 2. Assign addresses and enable routing

Use the [R1](../configs/r1/netplan/99-lab-network.yaml) and [SRV1](../configs/srv1/netplan/99-lab-network.yaml) Netplan files at `/etc/netplan/99-lab-network.yaml` on their respective guests. R1 has three tagged interfaces; SRV1 uses a static `10.77.30.10/24` and a default route through `10.77.30.1`. The final R1 file already includes the lab DNS address on `vlan30`; that resolver does not answer until step 6. Example from the R1 file:

```yaml
    vlan10:
      id: 10
      link: ens3
      addresses:
        - 10.77.10.1/24
```

On **each guest console** after installing its file, inspect merged config before applying it. Netplan merges files; the `99-` name does not replace the entire earlier configuration.

```bash
sudo chmod 600 /etc/netplan/99-lab-network.yaml
sudo netplan get
sudo netplan generate && sudo netplan apply
ip -br addr
ip route
```

On **R1**, check the tags and apply [the routing configuration](../configs/r1/sysctl.d/99-lab-routing.conf) installed at `/etc/sysctl.d/99-lab-routing.conf` (`net.ipv4.ip_forward=1`):

```bash
ip -d link show type vlan
sudo sysctl -p /etc/sysctl.d/99-lab-routing.conf
sysctl net.ipv4.ip_forward
```

R1 learns the three directly connected routes from the interface addresses, without a default route in the isolated design. The lab first used temporary VPCS addresses to separate gateway reachability from routed forwarding: a gateway responded with forwarding off, but inter-VLAN probes required forwarding to be on.

## 3. Replace temporary client addresses with DHCP

On **R1**, use [Kea's configuration](../configs/r1/kea/kea-dhcp4.conf) at `/etc/kea/kea-dhcp4.conf`. Kea listens on `vlan10` and `vlan20`; the `.10` reservations are outside the `.100–.149` pools. Match the reservation MACs to your VPCS instances if recreating the topology. Kea uses a persistent memfile lease database and advertises DNS `10.77.30.10` for both client subnets. Timer excerpt:

```json
"renew-timer": 900,
"rebind-timer": 1800,
"valid-lifetime": 3600,
```

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl enable --now kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server | grep DHCP4_LEASE_ALLOC
sudo cat /var/lib/kea/kea-leases4.csv
```

Run the lease-log and CSV checks after running `clear ip` (if replacing manual addressing), `dhcp`, and `show ip` at each **VPCS console**. Match client output against server allocations; service startup alone does not prove that clients obtained leases. The journal recorded Kea using raw sockets on the client interfaces, consistent with lease acquisition even though the selected IPv4 input chain has no explicit UDP 67 rule. Do not assume the same behavior if you change the socket mode or add a relay.

## 4. Load the IPv4 firewall

On **R1**, use [the nftables ruleset](../configs/r1/nftables.conf) at `/etc/nftables.conf`. It replaces the current ruleset (`flush ruleset`), so apply it only to the dedicated router, from its console. Its `table ip filter` defaults to drop on `input` and `forward`; `output` defaults to accept. It permits established traffic and narrowly allows client DNS and HTTP to SRV1. Actual excerpt from `forward`:

```nftables
ct state established,related accept
```

```nftables
iifname "vlan20" oifname "vlan30" ip saddr 10.77.20.0/24 ip daddr 10.77.30.10 tcp dport 80 counter accept
```

```bash
sudo nft -c -f /etc/nftables.conf
sudo systemctl enable --now nftables
sudo nft list ruleset
sudo nft list chain ip filter forward
```

After edits to an already loaded service, the recorded pattern was `sudo nft -c -f /etc/nftables.conf && sudo systemctl reload nftables`. Inspect the loaded policy as well as its syntax. Test counters before and after traffic without reloading between readings. See [validation](validation.md) for what the tests actually establish.

## 5. Secure guest administration

Use each host's supplied OpenSSH drop-in ([R1](../configs/r1/ssh/00-cloudlab.conf), [SRV1](../configs/srv1/ssh/00-cloudlab.conf)) at `/etc/ssh/sshd_config.d/00-cloudlab.conf`. Install only trusted public keys on the destination, check host identity, and confirm a fresh key login while keeping console access before disabling other login methods. The drop-ins keep public-key auth enabled, disable password, keyboard-interactive and root login, and allow only the designated user per guest. On **both guests**:

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin|allowusers) '
sudo sshd -t && sudo systemctl reload ssh.service
```

Verify a fresh permitted login and a password-only rejection separately. Do not infer the effective policy solely from a file name or load order. See [backup and recovery](backup-and-recovery.md) for the separate temporary Windows access path.

## 6. Bind local DNS on SRV1

Use [dnsmasq.conf](../configs/srv1/dnsmasq.conf) at `/etc/dnsmasq.conf`. The package's [defaults file](../configs/srv1/default/dnsmasq) retains its drop-in directory setting; it does not activate the commented `DNSMASQ_EXCEPT` example. Active directives from the selected `dnsmasq.conf`:

```ini
no-resolv
local=/lab.test/
host-record=web.lab.test,10.77.30.10
listen-address=10.77.30.10
bind-interfaces
no-hosts
```

On **SRV1**, validate syntax and verify the exact listeners. This binding keeps dnsmasq off the existing `systemd-resolved` loopback sockets; the service supplies local DNS, not external recursion.

```bash
sudo dnsmasq --test
sudo systemctl enable --now dnsmasq
sudo ss -luntp '( sport = :53 )'
```

On **R1**, direct queries verify the server; `getent` checks normal resolver configuration. These originate from R1, so use VPCS as a separate check of routed client name resolution.

```bash
dig @10.77.30.10 web.lab.test A
dig +tcp @10.77.30.10 web.lab.test A
dig @10.77.30.10 tidak-ada.lab.test A
getent ahostsv4 web.lab.test
```

## 7. Deploy, update and check the application

On **SRV1**, use the contents of `app/` as `~/cloudlab`, preserving the relative paths in [compose.yaml](../app/compose.yaml). It publishes `10.77.30.10:80:80` on `proxy` and sets `restart: unless-stopped` for both services. The [proxy config](../app/proxy/conf.d/default.conf) and [502 page](../app/proxy/errors/502.html) are mounted read-only. The [Dockerfile](../app/web/Dockerfile) copies the [backend config](../app/web/default.conf), [site](../app/web/site/index.html) and [404 page](../app/web/site/404.html) into the image. Proxy excerpt:

```nginx
    proxy_pass http://web:8080;
    proxy_set_header Host $host;
    proxy_connect_timeout 3s;
    proxy_read_timeout 5s;
```

```bash
cd ~/cloudlab
sudo docker compose config --quiet
sudo docker compose up -d --build
sudo docker compose ps -a
sudo docker compose exec web nginx -t
sudo docker compose exec proxy nginx -t
sudo docker compose logs --tail 30 proxy web
```

For a backend source update such as v1 → v2, the recorded path was `sudo docker compose build web`, then `sudo docker compose up -d --no-deps web`. A restart alone does not copy the edited site into an existing image. The proxy stayed up; the lab checked its config and reloaded it after backend recreation. For already built images, `sudo docker compose up -d --no-build --pull never` was observed to preserve v2. Retain local images if running offline. A proxy config-only change needs validation and reload rather than an image rebuild.

On **R1**, check real HTTP responses, not just connectivity. The `--resolve` form bypasses name resolution while retaining the `web.lab.test` host name; use it to distinguish a resolver failure from an HTTP path failure.

```bash
curl -i --max-time 8 http://web.lab.test/
curl -i --max-time 8 http://web.lab.test/tidak-ada
curl -i --max-time 8 --resolve web.lab.test:80:10.77.30.10 http://web.lab.test/
```

The pre-backup run observed v2 and the custom 404 after reboot. Diagnostic results and their limitations are in [troubleshooting](troubleshooting.md), [validation](validation.md), and the [evidence index](../evidence/README.md). See the [request-flow diagram](../topology/request-flow.png) for the network-to-app path. The [backup record](backup-and-recovery.md) covers what was transferred and why a checksum match is not a restored lab.

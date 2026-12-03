network
=======

Wired (and optionally WiFi) networking on the k3s nodes, through NetworkManager.

- `wired.yml` (tag `networking`): DHCP on `static_interface`, the DNS servers
  below, search domain `local`, clears stale manual addresses, then **reboots the
  node**. It runs in every untagged `deploy_k3s.yml` run, on all nodes in
  parallel, so never run that play untagged on a live cluster.
- `dns.yml` (tag `dns`, never runs untagged): sets only the DNS servers and
  applies them live with `nmcli device reapply`. No reboot, no link drop, one
  node at a time; each node's `/etc/resolv.conf` is checked before the next.
  Nodes already set are left alone.
- `wifi.yml`: disables WiFi when `disable_wifi` is true.

Variables (`defaults/main.yml`): `network_dns_servers`, `network_dns_search`;
`static_interface` comes from the inventory.

DNS
---

The nodes use **only DNS servers that serve the `lab.local` zone**:

| Server | What |
|---|---|
| `192.168.50.144` | DS918, slave of the lab.local zone, recursive |
| `192.168.50.180` | coredns-lab (Cilium LB VIP), authoritative primary, recursive |

**Never add the router (`.1`) or a public resolver (`1.1.1.1`).** They answer
NXDOMAIN for every `lab.local` name. k3s (containerd, kubelet) is a static
**musl** binary, and musl asks all listed nameservers at once and takes the first
answer. A fast NXDOMAIN from the router then wins over the right answer from
`.144`. Until 2026-12-03 the list was `.144 .1 1.1.1.1`, and Harbor pulls failed
at random with `lookup harbor.lab.local: no such host`
(roles/k3s README, "Name resolution"). glibc tools ask in order and hit `.144`
first, so `getent`/`dig` on the node looked fine the whole time.

`.144` comes first. `.180` sits behind the CNI, so it must never be the only
server: with Cilium down, `.144` still answers (the 2026-09-10 outage in gitops
AGENTS.md). The cost of dropping the router: with **both** `.144` and `.180`
down, the nodes resolve no names at all, public ones included. Images already on
the node still start (`IfNotPresent`); new pulls wait until DNS is back.

Apply only the DNS change:

```sh
ansible-navigator run playbooks/deploy_k3s.yml --tags dns \
  -i inventories/shared -i inventories/lab/k3s.yml \
  --vault-password-file ~/.ansible-vault-pass
```

Check a node (on the node):

```sh
grep nameserver /etc/resolv.conf
sudo k3s crictl pull harbor.lab.local/<project>/<repo>:<tag>
```

License
-------

MIT-0

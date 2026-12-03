k3s
===

Installs and configures k3s on the `k3s` group: `masters` run the server,
`workers` run the agent. Tasks (see `tasks/main.yml`), with their tags:

| Tasks | Tags | What |
|---|---|---|
| `enable-cgroup.yml` | `cgroup` | cgroup kernel flags on the Pis (reboots via the `reboot_pi` handler) |
| `install-storage-prereqs.yml` | `storage`, `longhorn` | Longhorn prerequisites |
| `install-master-nodes.yml`, `configure-master.yml` | `k3s`, `masters` | k3s server + node token |
| `install-worker-nodes.yml` | `k3s`, `workers` | k3s agent |
| `configure-registries.yml` | `k3s`, `registries` | containerd trust for the private registries (Harbor) |
| `uninstall.yml` | `k3s-cleanup` | only when that tag is asked for |
| `upgrade.yml` | (none) | k3s version upgrade; only via `playbooks/upgrade_k3s.yml`, see below |

Upgrading k3s
-------------

`k3s_version` (`inventories/lab/group_vars/all/k3s.yml`) is the release every
node runs. To upgrade:

1. Pick the new version from the **stable** channel
   (`curl -s https://update.k3s.io/v1-release/channels | jq -r '.data[] | select(.name=="stable") | .latest'`)
   and read its release notes. Move **one Kubernetes minor at a time**
   (v1.35 → v1.36 → v1.37); `upgrade.yml` refuses a bigger jump, and a downgrade.
2. Check the add-ons that pin a Kubernetes range against the new minor:
   Cilium (`roles/cilium`, its docs list the tested versions), Longhorn, Argo CD
   and Kyverno (gitops `platform/*`). Bump those first if needed.
3. Bump `k3s_version`, then run:

   ```sh
   ansible-navigator run playbooks/upgrade_k3s.yml \
     -i inventories/shared -i inventories/lab/k3s.yml \
     --vault-password-file ~/.ansible-vault-pass
   ```

   The play takes an etcd snapshot (`pre-upgrade-<version>-*`, see
   `kubectl get etcdsnapshotfiles`), upgrades the server, then each agent, **one
   node at a time**, by re-running the k3s install script with the same arguments
   the install tasks use. Each node must report the new version, `Ready`, and a
   Ready Cilium agent before the next one starts; any failure stops the run
   (`any_errors_fatal`). Nothing is drained: `KillMode=process` keeps the
   containers running across the k3s restart, as with the registries restart
   above. The server restart makes the API unavailable for about 30 s. A final
   play waits for every node and `ds/cilium` and lists pods that are not Running.
   A node already on `k3s_version` is skipped, so the play can be re-run.
4. Commit the bump (the version history is in the comment above `k3s_version`)
   and note the new version in gitops `AGENTS.md`.

**Do not use `deploy_k3s.yml --tags k3s` for upgrades.** Its master install task
has `creates: /usr/local/bin/k3s`, so it never touches an installed server, while
its agent task re-runs the install script on every worker **in parallel** — the
pin bump would then upgrade all agents at once, ahead of the server.

Rolling back: a Kubernetes minor cannot be downgraded in place (etcd, kubelet).
Restore the `pre-upgrade-*` snapshot with
`k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>` on the
server at the OLD version (reinstall it with `INSTALL_K3S_VERSION=<old>`), then
reinstall the agents at the old version. See the k3s docs on cluster restore.

Private registries (Harbor)
---------------------------

`configure-registries.yml` lets containerd on every node pull from
**`harbor.lab.local`** (the Harbor registry in gitops `platform/harbor-config`).
For each entry in `k3s_private_registries` (`defaults/main.yml`) it:

1. copies the lab root CA (`files/lab-root-ca.crt`, the same file as
   `gitops/lab-root-ca.crt`) to `/etc/rancher/k3s/lab-root-ca.crt`;
2. removes the `/etc/hosts` pin that earlier versions wrote, after checking that
   the node lists only lab DNS servers (see "Name resolution" below);
3. writes `/etc/rancher/k3s/registries.yaml` with `configs.<host>.tls.ca_file`;
4. if the CA or `registries.yaml` changed, restarts k3s (or k3s-agent) **one node
   at a time**. Each restart waits until containerd answers and has rendered
   `/var/lib/rancher/k3s/agent/etc/containerd/certs.d/<host>/hosts.toml` with the
   CA. If any node fails that check, the whole run stops (`any_errors_fatal`).
   `KillMode=process` on the k3s units keeps running containers alive. The master
   restart makes the API unavailable for about 30 s, so leader-election controllers
   (kyverno, cnpg, longhorn CSI sidecars, cilium-operator) restart once.

Run only this part:

```sh
ansible-navigator run playbooks/deploy_k3s.yml --tags registries \
  -i inventories/shared -i inventories/lab/k3s.yml \
  --vault-password-file ~/.ansible-vault-pass
```

Add `--limit k3s-node05.local` to try one node first, or `--check --diff` to preview.
**Never run the play untagged** for this. The untagged play includes the network
role, which reboots every node in parallel.

### Name resolution

containerd resolves `harbor.lab.local` through the lab DNS like everything else.
Nothing is pinned.

That only works because the nodes list **only** lab.local-aware DNS servers
(`network_dns_servers` in `roles/network`: the DS918 `.144` and coredns-lab
`.180`). The static k3s binary is built with **musl**, and its cgo resolver
(`GODEBUG=netdns=2` prints `hostLookupOrder(harbor.lab.local) = cgo`) asks every
nameserver in `/etc/resolv.conf` at once and takes the first answer. When the
router (`.1`) and `1.1.1.1` were listed too, they answered NXDOMAIN in 0-4 ms, as
fast as `.144` answered correctly, and pulls failed at random with
`lookup harbor.lab.local: no such host`. glibc tools (`getent`, `dig`, `curl`)
ask the servers in order, so they always reached `.144` first and looked fine. So
test with `sudo k3s crictl pull <image>`, never with `getent`.

From 2026-10-08 to 2026-12-03 the role worked around this with a
`192.168.50.200 harbor.lab.local` pin in `/etc/hosts`. On the three nodes flashed
with cloud-init `manage_etc_hosts: true` (`k3s-master01`, `k3s-node01`,
`k3s-node03`), cloud-init rewrote `/etc/hosts` at boot and the pin was lost: at
the boot of 2026-11-01 on the master, and at the power-cut boot of 2026-12-03 on
all three (Legion 0.12.2 pods stuck in `ImagePullBackOff` on node01). The role
now removes that pin, and refuses to while the node still lists a non-lab DNS
server.

To roll this out: `--tags dns` first (roles/network README), then
`--tags registries`.

### Credentials

Only TLS trust is configured, not credentials. Public Harbor projects pull
anonymously. A private project needs an `imagePullSecret` (a Harbor robot
account, sealed into the namespace that pulls).

### Adding a registry

Add its name to the lab DNS (gitops `coredns-lab` zone), add an entry to
`k3s_private_registries` (`host`) and rerun with
`--tags registries`. Its cert must come from the lab CA. Any other CA needs its
own `ca_file`, which the template does not support yet.

### Rotating the lab CA

Replace `files/lab-root-ca.crt` with the new `gitops/lab-root-ca.crt` and rerun.
The copy task changes, so every node restarts again, one at a time.

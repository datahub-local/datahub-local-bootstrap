# DataHub.local - Bootstrap

Bootstrap a Kubernetes cluster via Ansible for deploying [**DataHub.local**](https://datahub-local.alvsanand.com/). With this Ansible project you can easily bring up a Kubernetes cluster on machines running:

- [X] Debian
- [X] Ubuntu
- [X] Raspberry Pi OS
- [X] RHEL Family (CentOS, Redhat, Rocky Linux...)
- [X] SUSE Family (SLES, OpenSUSE Leap, Tumbleweed...)
- [X] ArchLinux

on processor architectures:

- [X] x64
- [X] arm64
- [X] armhf

**IMPORTANT CHANGES**:

- Use of [Ingress-Nginx Controller](https://kubernetes.github.io/ingress-nginx) insteaf of Traefik.

## System requirements

The control node **must** have Ansible 8.0+ (ansible-core 2.15+)

All managed nodes in inventory must have:
- Passwordless SSH access
- Root access (or a user with equivalent permissions) 

It is also recommended that all managed nodes disable firewalls and swap. See [K3s Requirements](https://docs.k3s.io/installation/requirements) for more information.

## Usage

First copy the sample inventory to `inventory.yml`.

```bash
cp inventory-sample.yml inventory.yml
```

Second edit the inventory file to match your cluster setup. For example:
```bash
k3s_cluster:
  children:
    server:
      hosts:
        k3s-server-0:
          host: 192.0.2.50
    agent:
      hosts:
        k3s-agent-1:
          host: 192.0.2.51
        k3s-agent-2:
          host: 192.0.2.52
```

If needed, you can also edit `vars` section at the bottom to match your environment.

If multiple hosts are in the server group the playbook will automatically setup k3s in HA mode with embedded etcd.
An odd number of server nodes is required (3,5,7). Read the [official documentation](https://docs.k3s.io/datastore/ha-embedded) for more information.

Setting up a loadbalancer or VIP beforehand to use as the API endpoint is possible but not covered here.


For Debian/Ubuntu OS, ensure python3-apt is installed in the machines:

```bash
uv run ansible k3s_cluster -i inventory.yml -b -m shell -a "apt-get update && apt-get install -y python3-apt"
```

Start provisioning of the cluster using the following command:

```bash
uv run ansible-playbook playbook/site.yml -i inventory.yml
```

## Adding a new node

To add a new node to a running cluster, declare it in `inventory.yml` under the `server` or the `agent` group and run `site.yml` limited to that node:

```bash
uv run ansible-playbook playbook/site.yml -i inventory.yml --limit datahublocal-amd-2
```

Only the new node is provisioned, the rest of the cluster is left untouched. Once the playbook finishes, check that the node joined:

```bash
kubectl get nodes
```

Note that adding a **server** node requires the cluster to be already running in HA mode with embedded etcd (the first server started with `--cluster-init`), and the total number of servers must stay odd (3, 5, 7...).

## Upgrading

A playbook is provided to upgrade K3s on all nodes in the cluster. It prunes Helm release-history
secrets, then upgrades K3s one server at a time and finally one agent at a time. Each node updates
its OS packages first; when a reboot is required, that reboot replaces the separate K3s restart so
the node is only restarted once. While each server is stopped, the kine sqlite datastore is backed
up to `/var/backups/k3s/` and vacuumed. To use it, update `k3s_version` with the desired version in
`inventory.yml` and run:

```bash
uv run ansible-playbook playbook/upgrade.yml -i inventory.yml
```

## Airgap Install

Airgap installation is supported via the `airgap_dir` variable. This variable should be set to the path of a directory containing the K3s binary and images. The release artifacts can be downloaded from the [K3s Releases](https://github.com/k3s-io/k3s/releases). You must download the appropriate images for you architecture (any of the compression formats will work).

An example folder for an x86_64 cluster:
```bash
$ ls ./playbook/my-airgap/
total 248M
-rwxr-xr-x 1 $USER $USER  58M Nov 14 11:28 k3s
-rw-r--r-- 1 $USER $USER 190M Nov 14 11:30 k3s-airgap-images-amd64.tar.gz

$ cat inventory.yml
...
airgap_dir: ./my-airgap # Paths are relative to the playbook directory
```

Additionally, if deploying on a OS with SELinux, you will also need to download the latest [k3s-selinux RPM](https://github.com/k3s-io/k3s-selinux/releases/latest) and place it in the airgap folder.


It is assumed that the control node has access to the internet. The playbook will automatically download the k3s install script on the control node, and then distribute all three artifacts to the managed nodes.

## Local Testing

A Vagrantfile is provided that provision a 5 nodes cluster using Vagrant (LibVirt or Virtualbox as provider). To use it:

```bash
vagrant up
```

By default, each node is given 2 cores and 2GB of RAM and runs Ubuntu 20.04. You can customize these settings by editing the `Vagrantfile`.

## Kubeconfig

After successful bringup, the kubeconfig of the cluster is copied to the control node  and merged with `~/.kube/config` under the `k3s-ansible` context.
Assuming you have [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) installed, you can confirm access to your **Kubernetes** cluster with the following:

```bash
kubectl config use-context k3s-ansible
kubectl get nodes
```

If you wish for your kubeconfig to be copied elsewhere and not merged, you can set the `kubeconfig` variable in `inventory.yml` to the desired path.

## Bootstrapping

A playbook is provided to bootstrap the K8s cluster with base services ([cert-manager](https://cert-manager.io/), [External Secrets](https://external-secrets.io/), [Agent Sandbox](https://agent-sandbox.sigs.k8s.io/), [KEDA](https://keda.sh/) and its [HTTP Add-on](https://keda.sh/http-add-on/), [Longhorn](https://longhorn.io/) and [ArgoCD](argo-cd.readthedocs.io)). To use it, update `Bootstrap` vars with the desired configuration of the services and run:

```bash
uv run ansible-playbook playbook/bootstrap.yml -i inventory.yml

# Update specific service
uv run ansible-playbook playbook/bootstrap.yml -i inventory.yml --tags only-argocd --extra-vars "enable_service_monitors=true"
```

Each service has its own `only-*` tag and its values live in `roles/bootstrap/defaults/main/values_<type>.yaml`, while
`roles/bootstrap/tasks/main.yml` keeps the (order sensitive) list of services to install.

## Maintenance

A playbook is provided to keep Helm release history bounded and to vacuum the kine sqlite
datastore. Helm stores every revision of a release as a Secret holding the whole rendered
chart (~0.6-0.9 MB for traefik and argo-cd), and ArgoCD has to LIST every Secret in the
cluster to build its resource tree, so ten revisions per release — Helm's default — is what
its cache pays for. On 2026-10-16 that list reached ~30 MB, the kube-apiserver could not
stream it, and all ten Applications sat at `sync=Unknown` for an hour with nothing
unhealthy in the cluster. The charts installed by `playbook/bootstrap.yml` therefore cap
their own history at two revisions (`kubernetes.core.helm`'s `history_max`), and this
playbook prunes what is already deployed — including anything a hand-run `helm` or
`helmfile` leaves behind, which no `history_max` reaches.

Both halves are tagged, so each is runnable on its own:

```bash
# Install the daily prune (script + systemd timer) without deleting anything
uv run ansible-playbook playbook/maintenance.yml -i inventory.yml --tags prune-install

# Prune now, and install the timer if it is not there yet
uv run ansible-playbook playbook/maintenance.yml -i inventory.yml --tags only-prune

# Prune now only, leaving the installed units alone
uv run ansible-playbook playbook/maintenance.yml -i inventory.yml --tags prune-run

# Vacuum the kine datastore (stops k3s on each server, one at a time)
uv run ansible-playbook playbook/maintenance.yml -i inventory.yml --tags only-vacuum
```

A bare run does both, and the vacuum half stops and starts k3s on every server in turn. Before
vacuuming, the kine sqlite datastore is copied to `k3s_maintenance_backup_dir`
(`/var/backups/k3s` by default) through SQLite's backup API, so the backup includes any WAL
contents; set `k3s_maintenance_backup_db: false` to skip the copy.

The prune keeps `k3s_maintenance_helm_history_keep` revisions of each release (one, so the
rollback target it gives up is one `helm rollback`) and is installed as
`{{ bin_dir }}/k3s-prune-helm-secrets`, run by the playbook and by
`k3s-prune-helm-secrets.timer` on the first server. The timer runs daily at
`k3s_maintenance_prune_on_calendar` (03:20 UTC + 5 min jitter, `Persistent=true`), and both
the schedule and the run itself are set in `roles/k3s_maintenance/defaults/main.yml`.

To confirm the schedule is in place:

```bash
uv run ansible -i inventory.yml datahublocal-orpi-0 -b -m shell -a "systemctl list-timers k3s-prune-helm-secrets.timer"
uv run ansible -i inventory.yml datahublocal-orpi-0 -b -m shell -a "systemctl start k3s-prune-helm-secrets.service && journalctl -u k3s-prune-helm-secrets.service -n 5 --no-pager"
kubectl get secrets -A -l owner=helm -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name'
```

The prune script pins `/etc/rancher/k3s/k3s.yaml`, so it works even when `KUBECONFIG`
points at a different kubeconfig.

Each node also runs `{{ bin_dir }}/k3s-prune-images` from the `k3s-prune-images` daily cron
(00:00, log under `/var/log/k3s-prune-images/`), installed by the `prereq` role. It keeps
pinned images, images referenced by running containers, and the newest version of every
tagged repository; every other image is pruned once it has not been used for
`k3s_image_prune_retention_days` (90) days. Last-use timestamps are kept in
`k3s_image_prune_state_file` (`/var/lib/k3s-image-prune/state.json`) so images used by
scale-to-zero workloads survive the daily prune. To test without deleting anything:

```bash
uv run ansible -i inventory.yml k3s_cluster -b -a '/usr/local/bin/k3s-prune-images --dry-run'
```

## Other commands

Furthermore, there are other playbook that helps you to manage the cluster:

- Reboot the K8s cluster in a safe manner, run:

  ```bash
  uv run ansible-playbook playbook/reboot.yml -i inventory.yml
  ```
- Shutdown the K8s cluster in a safe manner, run:

  ```bash
  uv run ansible-playbook playbook/shutdown.yml -i inventory.yml
  ```
- Execute shell command:

  ```bash
  uv run ansible -i inventory.yml k3s_cluster -m shell -a 'sudo systemctl restart systemd-timesyncd && sudo timedatectl show-timesync --all && date --rfc-3339=ns # --limit 'datahublocal-orpi-0'
  ```

### Debugging

For debugging purposes, you can run the bootstrapping against a local cluster. For that run:

```bash
k3d cluster create -v "/tmp/k3d/kubelet/pods:/var/lib/kubelet/pods@all" -p "8443:443@loadbalancer" --agents 2
```

In case you have problems with **ingress-nginx + oauth2-proxy**, run these commands to debug it:

```bash
kubectl logs -f -n kube-system daemonset/ingress-nginx-controller # Check ngnix logs

kubectl logs -f -n kube-system $(kubectl get pod -l 'app.kubernetes.io/name=oauth2-proxy' -n kube-system -o=name) # Check oauth2-proxy logs

kubectl run -it --rm --image=curlimages/curl curly -- sh # Run a pod with curl
```

Finally, when there are error in Ansible and you want to retrieve the variables:

```bash
uv run ansible -i inventory.yml -m debug -a 'msg={{hostvars}}' all | grep k3s_location
```

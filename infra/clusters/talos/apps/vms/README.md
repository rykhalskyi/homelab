# VMs on KubeVirt (Talos cluster)

KubeVirt + CDI live in `infra/clusters/talos/infrastructure/`; the VMs live
here: `omarchy/` (Arch + Hyprland/Quickshell) and `popos/` (Pop!_OS). They use
identical hardware. VMs are pinned to `node-three`
(`kubernetes.io/hostname`), the only node where VT-x, `/dev/kvm` and nested virt
were validated.

## Capacity

`node-three` has 6 vCPU / ~24 GiB allocatable (~5950m CPU) and runs `llamacpp`
(requests: 1 CPU / 4 GiB) alongside the VMs. Each VM has 4 vCPUs but requests
only 2 CPU / 6 GiB and sets a 4-CPU limit. The node's other workloads request
~2.5 CPU, so with one VM running total requests are ~5.5 of 5950m, leaving
~455m headroom.

Omarchy and Pop!_OS are never run at the same time and therefore share CPU
budget. A halted VM has no `virt-launcher` pod, so its requests do not count;
only start one VM at a time. CPU is still shared when llama.cpp is busy; the
running VM can use up to 4 CPU when llama.cpp is idle.

## Install flow (Omarchy)

1. Download the ISO to the workstation (6.1 GiB):

   <https://iso.omarchy.org/omarchy-4.5.0-x86.iso>

   Verify the published SHA-256/signature from <https://omarchy.org/>.

2. Upload it into `omarchy-iso` (never committed to Git):

   ```bash
   virtctl image-upload dv omarchy-iso -n vms --size=8Gi \
     --image-path=~/isos/omarchy-4.5.0-x86.iso \
     --no-create --insecure

   kubectl -n vms get dv omarchy-iso -w   # wait for Succeeded
   ```

3. Start the VM and open the console:

   ```bash
   virtctl start omarchy -n vms
   kubectl -n vms get vmi -w
   virtctl vnc omarchy -n vms
   ```

4. In the Omarchy installer:

   - Secure Boot and TPM are already off (UEFI with Secure Boot disabled, no
     vTPM), as Omarchy requires.
   - Select the 60 GiB `harddrive` for a full-disk install.
   - The installer defaults to full-disk encryption; set a passphrase.
   - Arch has virtio drivers in-kernel, so the disk is detected normally.

5. After installation, boot from the disk: set `bootOrder: 1` on `harddrive`
   and drop the ISO's boot order in `omarchy/vm.yaml` (commit and let Flux
   apply), or edit it in-cluster with `kubectl -n vms edit vm omarchy`.

## Install flow (Pop!_OS)

Same shape as Omarchy, with the `popos`/`popos-iso` names and a Pop!_OS ISO
from <https://pop.system76.com/> (verify the published checksum):

```bash
virtctl image-upload dv popos-iso -n vms --size=8Gi \
  --image-path=~/isos/pop-os_<version>_amd64_intel_<build>.iso \
  --no-create --insecure
kubectl -n vms get dv popos-iso -w   # wait for Succeeded

virtctl start popos -n vms
virtctl vnc popos -n vms
```

In the installer, install to the 60 GiB `harddrive` (virtio). Pop!_OS uses UEFI
with Secure Boot disabled here, so no TPM/Secure Boot setup is required. After
install, set `bootOrder: 1` on `harddrive` in `popos/vm.yaml` and drop the ISO's
boot order, or edit it in-cluster with `kubectl -n vms edit vm popos`.

Only run one VM at a time (Omarchy **or** Pop!_OS) — see Capacity.

## Access

The VNC console is the only inbound channel; the guest has public internet
access but cannot reach the LAN or the cluster:

```bash
virtctl vnc omarchy -n vms   # or: virtctl vnc popos -n vms
```

A USB tablet (`devices.inputs`) is attached so the guest receives absolute
pointer coordinates; without it the default PS/2 mouse is relative and the VNC
cursor drifts/offsets from the guest pointer.

## Network policy (internet only)

`networkpolicy.yaml` in each VM directory selects that VM's launcher pod
(`kubevirt.io/domain: omarchy` / `kubevirt.io/domain: popos`) and denies all
ingress. Egress is limited to the public internet: `0.0.0.0/0` minus
`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16` and
`100.64.0.0/10`, on TCP 80/443 and DNS. The guest cannot reach the LAN, other
pods/services, or the Kubernetes API. Cluster DNS (`kube-dns` at `10.96.0.10`)
is the one private exception, since the guest resolves through it. VNC still
works because `virtctl vnc` uses kubelet port-forward, not the pod network.

To restore full isolation, remove the `egress` rules from the policy (an empty
egress section denies everything). To allow LAN access temporarily, delete the
relevant policy and re-apply it after:

```bash
kubectl -n vms delete networkpolicy omarchy-isolated   # or: popos-isolated
# install / update
kubectl apply -k infra/clusters/talos/apps/vms
```

## Notes / risks

- **Guest DNS (masquerade + Cilium).** `masquerade` hands the guest the launcher
  pod's nameservers via DHCP. With the default `ClusterFirst` policy that is
  kube-dns (`10.96.0.10`), but on this Cilium cluster the guest→ClusterIP DNS
  path hangs even though IP egress works (`curl https://1.1.1.1` succeeds,
  hostnames don't). The Pop!_OS VM therefore sets `dnsPolicy: None` with public
  resolvers (`1.1.1.1`, `9.9.9.9`); the policy already allows DNS (udp/tcp 53) to
  the internet. The guest can't reach the LAN/cluster anyway, so cluster DNS is
  not needed. Apply the same to Omarchy if its DNS is ever needed.
- Omarchy explicitly requires Secure Boot and TPM **off**; Pop!_OS is configured
  the same way. Both manifests use UEFI with `secureBoot: false` and no TPM
  device.
- **Desktop needs GL.** Neither VM has GPU passthrough, so expect software
  rendering (llvmpipe) and a sluggish VNC desktop (Hyprland on Omarchy, GNOME on
  Pop!_OS). The installer is fine; a daily-driver desktop would want GPU
  passthrough or bare metal.
- **Talos caveat**: KubeVirt's `virt-launcher` userland is RHEL-based; upstream
  warns about very new host kernels. Kernel here is `6.18.57-talos`.
- `local-path` is RWO and node-local: no live migration; the VMs are pinned to
  `node-three`. Because of that, CDI's workload is pinned there too
  (`infrastructure/cdi/cdi-cr.yaml`) — otherwise an uploaded/imported volume can
  land on another node and the VM stays unschedulable.

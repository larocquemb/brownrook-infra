# Production platform versions and upgrade record

Verified operating baseline: 2026-12-30, KAN-132. These are production versions,
not a statement that every development environment has been upgraded.

| Component | Version | Deployment owner and source |
| --- | --- | --- |
| K3s, all three nodes | v1.36.8+k3s1 | Host binary; fresh server installation pin in `scripts/pve/50-install-k3s-server.sh` |
| cert-manager | v1.22.0 | Existing Helm release `cert-manager` in namespace `cert-manager`; default pin in `kubernetes/helm/idc/deploy-brownrook-idc.sh` |
| Argo CD | v3.6.7 | Upstream non-HA installation pinned in `kubernetes/platform/argocd/kustomization.yaml` |
| RabbitMQ | 4.4.2-management | Argo CD `ledger`; `home-budget-pipeline/deploy/rabbitmq/rabbitmq.yaml` |
| KEDA | 2.21.2 | Argo CD Helm Application; `kubernetes/gitops/apps/keda-app.yaml` |
| MetalLB | v0.16.2 native, L2 | Existing upstream-manifest installation; pin in `scripts/pve/60-enable-metallb.sh` |

Ansible was not used for this production upgrade sequence. Development backend
Ansible roles are separate: their RabbitMQ defaults and retained data were not
upgraded by this work. Do not change an existing development broker's image
without reviewing its own feature flags and migration path.

## Ownership and reproduction

Argo CD owns the application manifests and KEDA chart. cert-manager remains a
direct Helm release. MetalLB and the Argo CD installation remain bootstrap
resources; recording their pins does not introduce automatic reconciliation or
change ownership. Argo CD settings, SSO, RBAC, ingress and certificates are
managed separately by `kubernetes/gitops/argocd`. Required settings ConfigMap
labels (`app.kubernetes.io/part-of: argocd`) must remain in those GitOps files.

For an explicit Argo CD installation/update from this repository:

```sh
make platform-argocd-render > /tmp/brownrook-argocd-install.yaml
kubectl --context brownrook-k3s1 apply --server-side --dry-run=server -k kubernetes/platform/argocd
make platform-argocd-apply KUBE_CONTEXT=brownrook-k3s1
kubectl --context brownrook-k3s1 -n argocd get applications
```

Review ownership conflicts before forcing them. The installation overlay does
not include or replace the separate GitOps settings tree. The old v3.3.2
repo-server copyutil workaround is historical; v3.6.7 includes `ln -sf` upstream.

For the existing cert-manager Helm release, the only recorded custom setting was
`crds.enabled=true`. On the verified baseline the equivalent explicit operation is:

```sh
helm upgrade --install cert-manager cert-manager --repo https://charts.jetstack.io \
  --kube-context brownrook-k3s1 --namespace cert-manager --create-namespace \
  --version v1.22.0 --reset-values --set crds.enabled=true --wait --timeout 5m
kubectl --context brownrook-k3s1 get certificates,clusterissuers -A
```

Re-read current user values before a future upgrade: do not discard later
customizations with `--reset-values`. The full IDC deployment helper also applies
issuer credentials and an application chart; use the explicit Helm command when
only cert-manager needs maintenance. Credentials stay outside Git.

For MetalLB the pinned native manifest is appropriate to the current L2-only
configuration. Keep `brownrook-pool` (192.168.2.240-192.168.2.250),
`brownrook-l2` and Traefik's existing external IP 192.168.2.240. The bootstrap
script defaults to creating a test workload; use `RUN_TEST=0` for production
maintenance. Version 0.16.2 changes speaker memberlist key derivation; mixed
speakers cannot exchange gossip during the rollout, so ingress may briefly
interrupt. Verify all three speakers and the assigned IP after the rollout.

K3s was upgraded by manually replacing the verified binary and restarting the
server/agent service, server first and then agents. The server bootstrap helper
installs its pinned version on a fresh host; its existing-install branch only
restarts K3s and does not upgrade an existing binary. It is not an upgrade tool.
Do not reapply its server config to agents. Review the datastore and recovery
procedure independently before future upgrades.

## Upgrade results and operational state

* K3s: all three nodes Ready on v1.36.8+k3s1, containerd 2.3.8-k3s1.36.
* cert-manager: 1.19.4 -> 1.20.5 -> 1.21.4 -> 1.22.0. Three pods, three
  Certificates and two ClusterIssuers Ready. This checks current readiness,
  not a new external certificate issuance/renewal test.
* Argo CD: 3.3.2 -> 3.4.18 -> 3.5.13 -> 3.6.7. The settings cache lost
  discovery of unlabeled GitOps ConfigMaps; infrastructure PR 33 preserved the
  required labels. Final seven pods Ready and five Applications Synced/Healthy.
* RabbitMQ: 4.1.8 -> 4.2.9 -> 4.4.2. On 4.2.9, Paul enabled
  `rabbitmq_4.2.0` and `khepri_db`, verified migration, then followed the supported
  direct 4.2.x -> 4.4.x path. After 4.4.2, all listed stable feature flags were
  enabled. This state is retained in the broker PVC, not an Argo CD resource.
  A rebuild using an old broker datastore must complete the required staged
  metadata migration; changing an image alone does not perform prerequisites.
  Fresh 4.4 deployments use Khepri by default.
* RabbitMQ's 21 `receipts.v1.dead` messages were preserved. Work queues were
  empty. Result consumers temporarily lost DNS resolution, restarted and
  reconnected; two result consumers were observed. `check_local_alarms` reports
  deprecated/no-op on 4.4.2; use `check_running`, queue/consumer state and
  monitoring rather than treating that command as a valid alarm check.
* KEDA: 2.20.2 -> 2.21.2. Three pods Ready, production receipt-worker
  ScaledObject Ready, min/max 1/3. Inactive is expected for an empty queue.
  Paul removed the orphaned `kan92-validation-f5f2210b1ea6` ScaledObject after
  its target was verified absent; its owned HPA was garbage-collected.
* MetalLB: 0.14.5 -> 0.16.2, one controller and three speakers Ready,
  zero restarts in replacement pods, Traefik retained 192.168.2.240.

Application PRs 264/265 record RabbitMQ image changes. Infrastructure PR 34
records the KEDA chart change. No end-to-end new-receipt or browser SSO test,
node-failure exercise, GPU validation rerun or restore test is implied by these
readiness checks. Database versions and other platform components were not
upgraded in this sequence.


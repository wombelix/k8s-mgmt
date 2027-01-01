<!--
SPDX-FileCopyrightText: 2026 Dominik Wombacher <dominik@wombacher.cc>

SPDX-License-Identifier: Apache-2.0
-->

# k8s-mgmt

<!-- markdownlint-disable MD013 -->
[![REUSE status](https://api.reuse.software/badge/github.com/wombelix/k8s-mgmt)](https://api.reuse.software/info/github.com/wombelix/k8s-mgmt)
[![Mirror](https://github.com/wombelix/k8s-mgmt/actions/workflows/mirror.yml/badge.svg)](https://github.com/wombelix/k8s-mgmt/actions/workflows/mirror.yml)
[![Configure nodes with Ansible](https://github.com/wombelix/k8s-mgmt/actions/workflows/ansible.yml/badge.svg)](https://github.com/wombelix/k8s-mgmt/actions/workflows/ansible.yml)
<!-- markdownlint-enable MD013 -->

## Table of Contents

* [Overview](#overview)
* [Repo layout](#repo-layout)
* [Requirements](#requirements)
* [Tasks](#tasks)
* [Runbooks](#runbooks)
* [How it works](#how-it-works)
* [Source](#source)
* [Architecture Decision Records](#architecture-decision-records)
* [Contribute](#contribute)
* [License](#license)

## Overview

Bootstrap and management of my k8s clusters.

* Ansible configures the node, installs k3s and bootstraps Flux.
  A GitHub Actions pipeline runs it on push to `main`.
* Flux syncs the cluster's folder in `clusters/` from this repo.
  The cluster folder also applies `infrastructure/` in two groups:
  controllers first, then the configs that need them, for example
  system-upgrade-controller and its k3s upgrade Plan.
* Secrets are encrypted with SOPS and age and stored in Git. Each cluster
  has its own age key.

Current clusters: `lab.wombacher.dev`.

The examples below use `lab.wombacher.dev`. Replace it with your host.
A host's cluster folder is its name with dashes instead of dots, for
example `clusters/lab-wombacher-dev/`.

## Repo layout

* `ansible/bootstrap.yml`: runs as root after a VM rebuild. Creates the
  admin users, upgrades all packages, reboots if needed.
* `ansible/site.yml`: entry point for all other runs. Imports:
  * `ansible/node.yml`: sshd hardening, unattended-upgrades, k3s.
  * `ansible/cluster.yml`: helm on the node, Flux Operator, FluxInstance.
* `ansible/kubeconfig.yml`: copies the kubeconfig to your machine.
* `ansible/inventory.yml`: one entry per cluster host with its pod and
  service ranges. Shared settings are in `all.vars`.
* `ansible/files/`: SSH public keys, one file per account.
  `known_hosts` holds the host keys the pipeline trusts.
* `clusters/<cluster folder>/`: synced by Flux. FluxInstance, the
  Flux Operator ResourceSet and two Kustomizations: `infra-controllers`
  for `infrastructure/controllers/`, then `infra-configs` for
  `infrastructure/configs/`.
* `infrastructure/controllers/`: lists the folders with controllers and
  their CRDs. A new infrastructure folder goes here or in `configs/`.
* `infrastructure/configs/`: lists the folders that need the CRDs and
  webhooks of the controllers.
* `infrastructure/system-upgrade/`: system-upgrade-controller and the
  k3s upgrade Plan.
* `infrastructure/cert-manager/`: cert-manager from its Helm chart.
* `infrastructure/cert-manager-issuers/`: Let's Encrypt staging and
  production ClusterIssuers. Applied after cert-manager is ready.
* `infrastructure/pod-identity-webhook/`: amazon-eks-pod-identity-webhook
  for AWS IAM roles for pods.
* `infrastructure/istio/`: Istio ambient from its Helm charts: base,
  istiod, CNI agent and ztunnel.
* `infrastructure/istio-config/`: the mesh-wide `STRICT` mTLS policy.
  Applied after the Istio CRDs exist.
* `infrastructure/istio-ingress/`: the shared ingress Gateway, the
  HTTP to HTTPS redirect and the admission policy for port 80 and
  ListenerSets.
* `infrastructure/kyverno/`: Kyverno from its Helm chart.
* `infrastructure/kyverno-policies/`: the GeneratingPolicy for the
  default ingress policy in every namespace. Applied after Kyverno is
  ready.
* `infrastructure/network-policies/`: the policies for kube-system,
  which Kyverno skips.
* `.github/workflows/ansible.yml`: runs `task site` on push to `main`.
* `.github/workflows/pre-commit.yml`: runs pre-commit on the files a
  pull request changes.
* `renovate.json5`: Renovate config for dependency update pull requests.
* `collections/requirements.yml`: Ansible collections. Installed into
  `collections/`, which Git ignores.
* `Taskfile.yml`: all commands.
* `.sops.yaml`: SOPS recipients, one rule per cluster folder.
* `.params2env.yaml`: the repo's SSM parameters, for manual
  troubleshooting with `params2env read`. Prints secrets to stdout.

## Requirements

* `ansible`, `task` and the `aws` CLI.
* An AWS login for `/projects/k8s-mgmt/` in SSM. `task secret` reads
  from it, [Create an age key](#create-an-age-key) writes to it.
* Your SSH key for the `wombelix` account.
* Optional: `kubectl`, `sops`, `age`, `params2env`.

Run `task deps` once per clone.

## Tasks

* `task deps`: installs the Ansible collections into `collections/`.
* `task bootstrap`: connects as root, creates `wombelix` and `k8s-mgmt`,
  upgrades all packages, reboots if needed. Only after a VM rebuild.
* `task site`: configures the node and bootstraps Flux. Safe to rerun.
* `task secret CLUSTER=<host>`: pushes the cluster's `sops-age` Secret
  from SSM. After a rebuild and after a key rotation. `SSH_USER`
  defaults to `wombelix`.
* `task kubeconfig`: writes `~/.kube/<host>.yaml` for local tools.

`bootstrap`, `site` and `kubeconfig` run against all hosts. Arguments
after `--` go to `ansible-playbook`. Limit a run to one cluster with
`--limit`, for example:

```sh
task site -- --limit lab.wombacher.dev --check --diff
```

## Runbooks

### Add a cluster

1. Create a Hetzner Cloud VM with a Debian 13 image and your SSH key for
   root. Turn on Backups and delete protection. Keep rebuild protection
   off.
2. Set DNS: A and AAAA records for the host, and the reverse DNS of both
   IPs to the host name.
3. Add the host to `all.hosts` in `ansible/inventory.yml`. Don't push
   this yet, the pipeline would fail on the new host. Set
   `k3s_cluster_cidr` and `k3s_service_cidr`: copy the IPv4 ranges and
   create a new ULA prefix. Run `openssl rand -hex 5`, put `fd` in front
   and split the result into groups of four, so `a1b2c3d4e5` becomes
   `fda1:b2c3:d4e5`. Pods get `<prefix>::/56`, services get
   `<prefix>:100::/112`.
4. Create an age key for the cluster, see
   [Create an age key](#create-an-age-key).
   Add both of its parameters to `.params2env.yaml`.
5. Add a rule to `.sops.yaml` for `^clusters/<cluster folder>/` with the
   new public key and the recovery key. Copy the existing rule.
6. Copy an existing cluster folder to `clusters/<cluster folder>/`.
   Change `sync.path` in `flux-instance.yaml` to the new folder.
7. Commit and push everything except `ansible/inventory.yml`.
8. Follow [New or rebuilt VM](#new-or-rebuilt-vm). Its last step pushes
   the inventory.

### New or rebuilt VM

1. Rebuild the VM with a Debian 13 image, in the Hetzner console or with
   `hcloud server rebuild`. Skip this for a new VM. The rebuild keeps
   the root SSH key.
2. Remove the old host key with `ssh-keygen -R lab.wombacher.dev`. On
   the first connect, compare the fingerprint with
   `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` in the Hetzner
   console.
3. `task deps`
4. `task bootstrap -- --limit lab.wombacher.dev`
5. `task site -- --limit lab.wombacher.dev`
6. `task secret CLUSTER=lab.wombacher.dev`
7. `task kubeconfig -- --limit lab.wombacher.dev`
8. Publish the new service account key. A rebuild creates a new signing
   key, and AWS rejects pod tokens until the new JWKS is published. Run
   in your domain-mgmt clone, then push to `main`:

   ```sh
   export KUBECONFIG=~/.kube/lab.wombacher.dev.yaml
   J=static/oidc.wombacher.dev/lab-wombacher-dev/openid/v1/jwks
   echo "$(kubectl get --raw /openid/v1/jwks)" > "$J"
   git add "$J" && git commit -s -m "feat(workers): update 'lab.wombacher.dev' JWKS after rebuild"
   ```

   After the domain-mgmt pipeline ran, both commands print the same:

   ```sh
   curl -s https://oidc.wombacher.dev/lab-wombacher-dev/openid/v1/jwks
   kubectl get --raw /openid/v1/jwks
   ```

9. Trigger Flux. Its first run failed without the `sops-age` Secret and
   would retry only after 10 minutes. Then check that all objects show
   `READY True`:

   ```sh
   export KUBECONFIG=~/.kube/lab.wombacher.dev.yaml
   kubectl -n flux-system annotate --overwrite kustomization flux-system \
     reconcile.fluxcd.io/requestedAt="$(date +%s)"
   kubectl -n flux-system get fluxinstance,kustomization,helmrelease
   ```

10. Put the host key in `ansible/files/known_hosts`, see the comment in
    the file. Commit and push, for a new host together with
    `ansible/inventory.yml`. The pipeline run should report `changed=0`.

Until step 10, every pipeline run fails on this host.

### Change a node

1. Edit files in `ansible/`.
2. Preview with `task site -- --check --diff`.
3. Commit and push to `main`. The pipeline runs `task site`.

A local `task site` works too. A second run reports `changed=0`.

Changes to `cluster-cidr` or `service-cidr` only work on a new cluster.
Don't push them before a rebuild, run `task site` from the local change
during [New or rebuilt VM](#new-or-rebuilt-vm).

### Change a cluster

Edit the cluster's folder in `clusters/`, commit and push to `main`.
Flux syncs it every minute.

### Create an age key

Run this for a new cluster or a key rotation. Replace the host in
`P=...`:

```sh
P=/projects/k8s-mgmt/lab.wombacher.dev
umask 077 && age-keygen -o /dev/shm/cluster.agekey
grep '^AGE-SECRET-KEY-' /dev/shm/cluster.agekey \
  | params2env create --path "$P/age-private-key" \
    --type SecureString --kms alias/backend-encryption \
    --region eu-central-1 --replica eu-west-1 --overwrite
params2env create --path "$P/age-public-key" \
  --value "$(age-keygen -y /dev/shm/cluster.agekey)" \
  --region eu-central-1 --replica eu-west-1 --overwrite
age-keygen -y /dev/shm/cluster.agekey
shred -u /dev/shm/cluster.agekey
```

The last `age-keygen` prints the public key for `.sops.yaml`.

### Rotate a cluster age key

1. Put your recovery key in `~/.config/sops/age/keys.txt`, so `sops` can
   decrypt the existing files.
2. [Create an age key](#create-an-age-key) for the cluster.
3. Replace the cluster public key in the cluster's rule in `.sops.yaml`.
4. Run `sops updatekeys <file>` for every `*.sops.yaml` file in the
   cluster folder.
5. Commit and push.
6. `task secret CLUSTER=lab.wombacher.dev`

Flux cannot decrypt between steps 5 and 6.

### Local kubeconfig

```sh
task kubeconfig -- --limit lab.wombacher.dev
export KUBECONFIG=~/.kube/lab.wombacher.dev.yaml
```

Cluster, context and user all use the host name. Never copy this file to
CI. Its client certificate cannot be revoked without a k3s
certificate rotation.

### Add an app

The app repo holds everything, this repo needs no change. Use the
staging issuer first, then switch to `letsencrypt-production`.

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: app
  namespace: <app namespace>
spec:
  secretName: app-tls
  dnsNames:
    - <host>
  issuerRef:
    kind: ClusterIssuer
    name: letsencrypt-staging
---
apiVersion: gateway.networking.k8s.io/v1
kind: ListenerSet
metadata:
  name: app
  namespace: <app namespace>
spec:
  parentRef:
    name: ingress
    namespace: istio-ingress
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      hostname: <host>
      tls:
        certificateRefs:
          - name: app-tls
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app
  namespace: <app namespace>
spec:
  parentRefs:
    - kind: ListenerSet
      group: gateway.networking.k8s.io
      name: app
  hostnames:
    - <host>
  rules:
    - backendRefs:
        - name: <service>
          port: <port>
```

The namespace joins the mesh and gets its NetworkPolicy on its own. Pods
must meet Pod Security `restricted`.

## How it works

### Accounts and SSH

* `wombelix`: your account for manual runs.
* `k8s-mgmt`: for the pipeline. Private key in SSM
  `/projects/k8s-mgmt/ssh-private-key-openssh`, the same on all hosts.
* Both have passwordless sudo. Public keys are in `ansible/files/`.
* `task site` turns off root login and password login. After that,
  `task bootstrap` can no longer connect as root. To rerun its tasks on
  a running node: `task bootstrap -- -e ansible_user=wombelix`.
* The pipeline connects with `-e ansible_user=k8s-mgmt`.

### Pipeline

* `.github/workflows/ansible.yml` runs on push to `main` when Ansible
  files, the Taskfile or the workflow change, and on manual dispatch.
* It assumes the repo's GitHub OIDC role and pipes the `k8s-mgmt` SSH
  key from SSM into `ssh-agent`.
* It trusts only the host keys in `ansible/files/known_hosts`. A changed
  host key fails the run.
* `task bootstrap` and `task secret` stay manual.
* `.github/workflows/pre-commit.yml` runs on every pull request. It uses
  the pre-commit action from `wombelix/build-helper-scripts` and only
  checks the changed files.

### Updates

Maintenance runs every night between 03:00 and 07:00 `Europe/Berlin`.
The node itself runs in UTC.

* k3s: installed once from the stable channel. system-upgrade-controller
  upgrades it to the latest stable release. Upgrades start between
  03:00 and 04:00.
* Debian: package lists refresh between 03:30 and 03:45.
  unattended-upgrades starts between 04:00 and 04:30 and installs all
  updates from the main archive, `-updates` and `-security`. It reboots
  right after, if needed. Major Debian releases stay manual, for example
  with a VM rebuild.
* Flux: the FluxInstance uses `2.x`, so the operator upgrades Flux.
* Flux Operator: installed once with helm, then upgraded by the
  ResourceSet `flux-operator.yaml` in the cluster folder.
* cert-manager: the OCIRepository uses `1.x`, so Flux upgrades it to
  every new 1.x release.
* Istio: the four OCIRepositories use `1.x`, so Flux upgrades Istio to
  every new 1.x release. Pods in the mesh lose their network for about a
  second while ztunnel restarts.
* Kyverno: the OCIRepository uses `3.x`, so Flux upgrades it to every
  new 3.x chart release.
* Renovate opens pull requests for GitHub Actions, pre-commit hooks,
  Ansible collections, the system-upgrade-controller release and
  amazon-eks-pod-identity-webhook.
  Minor and patch updates merge on their own once the pre-commit check
  passes. Major updates and updates in `ansible.yml` or
  `collections/requirements.yml` wait for review, a merge of those two
  runs the playbook. Open items are listed in the Dependency Dashboard
  issue.

### Kubernetes API

* Port 6443. The certificate covers the host name and the public IPv4
  and IPv6 addresses.
* `ansible/cluster.yml` runs helm and `k3s kubectl` on the node, so no
  kubeconfig leaves the node during a run.

### Networking

* Dual-stack, IPv4 is the primary family.
* Pods use `10.42.0.0/16` and `fd61:4655:2980::/56`, services use
  `10.43.0.0/16` and `fd61:4655:2980:100::/112`. Outgoing IPv6 from
  pods is NATed to the node address.
* The bundled Traefik is disabled. The Istio Gateway `ingress` in
  `istio-ingress` listens on ports 80 and 443 of both node addresses.
  Port 80 only serves HTTP-01 challenges and redirects everything else
  to HTTPS.
* Apps add their HTTPS listener with a ListenerSet in their own
  namespace, see [Add an app](#add-an-app).
* The ValidatingAdmissionPolicy `ingress-gateway-rules` refuses routes
  from other namespaces on the shared Gateway, except cert-manager's
  challenge routes. It also refuses ListenerSets with a listener other
  than HTTPS.

### Encryption in transit

* Istio ambient encrypts all traffic between pods with mTLS, also on
  the same node. No sidecar, no label and no change in the app.
* Every pod joins the mesh, except pods in the namespaces in
  `excludeNamespaces` in `infrastructure/istio/istio.yaml` and pods
  with the label `istio.io/dataplane-mode: none`. Add every new
  infrastructure namespace to that list.
* The mesh-wide PeerAuthentication `STRICT` makes pods in the mesh
  refuse plain text from outside the mesh.
* Check that a pod is in the mesh:

  ```sh
  kubectl -n <namespace> get pod <pod> -o jsonpath='{.metadata.annotations.ambient\.istio\.io/redirection}'
  ```

  `enabled` means it is.

### Certificates

* cert-manager issues certificates from Let's Encrypt with HTTP-01
  through the Istio Gateway. Its challenge routes take precedence over
  the HTTPS redirect, because they name the exact host.
* Certificates belong in the app namespace, next to the app's
  ListenerSet.
* Two ClusterIssuers: `letsencrypt-staging` and
  `letsencrypt-production`. Staging certificates are not trusted by
  browsers, but staging has much higher rate limits.
* Apps start with staging. Once an app is ready for real use, switch the
  issuer of its Certificate to production:

  ```yaml
  spec:
    issuerRef:
      kind: ClusterIssuer
      name: letsencrypt-staging
  ```

* Check a certificate with
  `kubectl -n <namespace> get certificate`. `READY True` means it was
  issued.
* The cert-manager CRDs stay installed if cert-manager is removed.
  Deleting them would delete every Certificate.

### Secrets

* Each cluster has its own age key. The private key is in SSM at
  `/projects/k8s-mgmt/<host>/age-private-key`.
* `.sops.yaml` has one rule per cluster folder. It encrypts `data` and
  `stringData` in `*.sops.yaml` files for two recipients:
  * the cluster key
  * your personal recovery key, kept outside AWS
* Files outside a cluster folder match no rule, so `sops` refuses to
  encrypt them.
* Encrypt a file from the repo root:

  ```sh
  sops encrypt --in-place clusters/lab-wombacher-dev/my-secret.sops.yaml
  ```

* Flux decrypts with the `sops-age` Secret in `flux-system`.
* `task secret` pipes the private key from `aws ssm get-parameter` over
  SSH into `k3s kubectl`. It never passes through Ansible, an
  environment variable or a file.

### AWS roles for pods

* ServiceAccount tokens are signed for the issuer
  `https://oidc.wombacher.dev/<cluster folder>`. The discovery document
  and the JWKS are in the domain-mgmt repo under
  `static/oidc.wombacher.dev/<cluster folder>/`. After a rebuild,
  publish the new JWKS, see step 8 of [New or rebuilt VM](#new-or-rebuilt-vm).
* In the AWS account that holds the roles: one IAM OIDC provider per
  issuer URL with the audience `sts.amazonaws.com`. A role's trust policy
  matches ServiceAccounts with the `sub` claim, for example:

  ```json
  "Condition": {"StringEquals": {
    "oidc.wombacher.dev/lab-wombacher-dev:aud": "sts.amazonaws.com",
    "oidc.wombacher.dev/lab-wombacher-dev:sub": "system:serviceaccount:<namespace>:<serviceaccount>"
  }}
  ```

* In the cluster: annotate the app's ServiceAccount with the role ARN:

  ```yaml
  metadata:
    annotations:
      eks.amazonaws.com/role-arn: arn:aws:iam::<account>:role/<role>
  ```

* At pod creation the webhook adds `AWS_ROLE_ARN`,
  `AWS_WEB_IDENTITY_TOKEN_FILE`, the token mount and, unless set,
  `AWS_REGION` and `AWS_DEFAULT_REGION` with `eu-central-1`.
* Pods created before the annotation, or while the webhook was down,
  have no credentials. Restart them with
  `kubectl -n <namespace> rollout restart deployment/<name>`.

### Pod security and network policies

* Pod Security `restricted` is the default for every namespace except
  kube-system. Pods must run as non-root, drop all capabilities, disallow
  privilege escalation and use the `RuntimeDefault` seccomp profile.
  Check a manifest with `kubectl apply --dry-run=server`.
* Every namespace has the NetworkPolicy `namespace-ingress`. It allows
  ingress from the same namespace, from the node, and from the ingress
  gateway on port 15008, where Istio sends the encrypted traffic.
* Kyverno creates it in every new namespace and recreates it if it is
  changed or deleted. kube-system and kyverno keep their own copy.
* Extra rules for one component are next to that component, for example
  `infrastructure/istio-ingress/network-policy.yaml`.
* The API server audit log is at `/var/log/k3s-audit/audit.log` on the
  node. It holds writes only.

## Source

The primary location is:
[github.com/wombelix/k8s-mgmt](https://github.com/wombelix/k8s-mgmt)

Mirrors are available on
[Codeberg](https://codeberg.org/wombelix/k8s-mgmt) and
[Gitlab](https://gitlab.com/wombelix/k8s-mgmt).

## Architecture Decision Records

**What** was decided and **why** can be found in [docs/adr/](docs/adr/).

## Contribute

Pick the platform you prefer and are most comfortable with.

Provide feedback, open an issue or create a pull / merge request.

## License

Unless otherwise stated: `Apache 2.0`

All files contain license information either as a
`header comment` or a `corresponding .license` file.

[REUSE](https://reuse.software) from the [FSFE](https://fsfe.org/)
is implemented to verify license and copyright compliance.

<!--
SPDX-FileCopyrightText: 2026 Dominik Wombacher <dominik@wombacher.cc>

SPDX-License-Identifier: Apache-2.0
-->

# Security and best practice review

Review date: 2026-12-19. Focus: security, hardening and best practices for
Kubernetes, Ansible, Flux, GitHub Actions and the other tools in this repo.

## Table of Contents

* [Scope](#scope)
* [How to use this document](#how-to-use-this-document)
* [Background](#background)
* [Decisions taken during the review](#decisions-taken-during-the-review)
* [Open decisions](#open-decisions)
* [Finding index](#finding-index)
* [High findings](#high-findings)
* [Medium findings](#medium-findings)
* [Low findings](#low-findings)
* [Accepted risks from ADRs](#accepted-risks-from-adrs)
* [Findings in other reviews that name this repo](#findings-in-other-reviews-that-name-this-repo)
* [Checked without finding](#checked-without-finding)
* [Open checks](#open-checks)
* [Suggested order of work](#suggested-order-of-work)
* [How the facts were verified](#how-the-facts-were-verified)
* [Check commands](#check-commands)

## Scope

Line numbers refer to these commits.

| Repository | Commit | Read |
| --- | --- | --- |
| `k8s-mgmt` (this repo) | `7de9203` | in full, all 28 ADRs included |
| `git-repo-mgmt` | `3c695f0` | `REVIEW.md`, `repo_k8s-mgmt.tf`, `repo_domain-mgmt.tf`, `modules/repos/aws_iam.tf`, parts of `modules/repos/locals.tf` |
| `build-helper-scripts` | `7ea23bf` | `.github/workflows/mirror.yml`, `.github/actions/pre-commit/action.yml` |
| `domain-mgmt` | `a3af4ad` | `workers_wombacher_dev.tf`, `.github/workflows/opentofu.yml`, `.params2env.yaml`, `static/`, the `lab` records in `records_wombacher_dev.tf` |

`git-repo-mgmt/REVIEW.md` is named "repo review" below. Its findings are
written as "repo H1" and so on. Findings of that review that need work for
this repo are repeated here with all facts, so this document can be used
alone.

No access to a cluster, to a node, to AWS, to Hetzner or to the GitHub API
was available. All statements about deployed state come from the code.
Everything that needs a look at a live system is listed in
[Open checks](#open-checks).

## How to use this document

* Each finding has an ID, the affected files with line numbers, the
  problem, a fix plan and a source.
* Fix one finding per change. Follow [Check commands](#check-commands).
* Code snippets are drafts. None of them was applied or tested.
* Line numbers drift. If a line does not match, search for the task name
  or the resource name that the finding mentions.
* Statements marked "Not verified" could not be confirmed from docs or
  code. Confirm them before acting on them.
* A fix that changes an accepted ADR needs a new ADR, see ADR-0001.
* Severity: High means a path to root on the nodes or to cluster-admin
  from outside the intended path, or a missing base control. Medium means
  a control that does not do what its name says, or a clear gap. Low
  means cleanup, consistency and small hardening.

## Background

### Identifiers

| Item | Value |
| --- | --- |
| Cluster | `lab.wombacher.dev`, one Hetzner Cloud VM, Debian 13, k3s single node |
| Cluster folder | `clusters/lab-wombacher-dev/` |
| AWS account | `992382418145`, the automation account |
| Pipeline role | `GitHubOIDC-k8s-mgmt-ResourceAccess` |
| SSM path of the repo | `/projects/k8s-mgmt/`, in `eu-central-1` and `eu-west-1` |
| Pipeline SSH key | `/projects/k8s-mgmt/ssh-private-key-openssh` |
| Cluster age key | `/projects/k8s-mgmt/lab.wombacher.dev/age-private-key` |
| KMS key | alias `backend-encryption` |
| Token issuer | `https://oidc.wombacher.dev/lab-wombacher-dev` |
| Admin accounts on the node | `wombelix` (person), `k8s-mgmt` (pipeline) |

### How the parts work together

1. `ansible/bootstrap.yml` runs once as root after a VM rebuild. It
   creates the two admin accounts with their SSH keys and passwordless
   sudo.
2. `ansible/site.yml` runs as an admin account. `node.yml` sets two sshd
   options, unattended-upgrades and the k3s config, then installs k3s
   from `get.k3s.io`. `cluster.yml` installs helm from the upstream
   script, installs Flux Operator with helm and applies the FluxInstance.
3. `.github/workflows/ansible.yml` runs `task site` on every push to
   `main` that changes Ansible files, the Taskfile, the collection list
   or the workflow. It assumes the pipeline role through GitHub OIDC,
   reads the pipeline SSH private key from SSM into `ssh-agent` and
   connects as `k8s-mgmt`.
4. Flux syncs `clusters/lab-wombacher-dev/` from the public GitHub repo
   at `refs/heads/main` over HTTPS. Two Kustomizations apply
   `infrastructure/controllers/` and then `infrastructure/configs/`.
   Flux runs with `multitenant: false`.
5. Flux follows version ranges for Flux, Flux Operator, cert-manager,
   Istio and Kyverno. system-upgrade-controller follows the k3s stable
   channel every night. Debian updates install every night.
6. Renovate updates GitHub Actions, pre-commit hooks, the Ansible
   collection, system-upgrade-controller and pod-identity-webhook. Minor,
   patch and digest updates merge on their own after the pre-commit
   check.
7. Secrets in Git are encrypted with SOPS for the cluster age key and a
   recovery key. `task secret` pipes the age private key from SSM over
   SSH into the cluster.
8. Pods get AWS credentials through the public token issuer. The JWKS of
   the cluster is a static file in `domain-mgmt`, served by a Cloudflare
   Worker.
9. `.github/workflows/mirror.yml` calls the reusable mirror workflow of
   `build-helper-scripts` on every push to `main`. That workflow assumes
   the same pipeline role.

### Trust chain

Each of these reaches root on every node and cluster-admin on every
cluster, without any other step:

* a push to `main` of this repo, see H2
* an update that Renovate merges on its own, see H2
* a move of one of the tags or branches that the workflows reference,
  see H1
* the pipeline SSH private key or a session of the pipeline role, see H1
* the AWS SSO admin role, which may assume the pipeline role
  (`git-repo-mgmt/modules/repos/aws_iam.tf:33-48`)
* the Hetzner account, through the console, rescue mode and snapshots
* the chart and image publishers that Flux follows, see M5

A push to `main` of `domain-mgmt`, or control of the Cloudflare account,
reaches every AWS role that trusts the token issuer, see M9.

In the planned state a push to an app repo also reaches cluster-admin,
see H3.

### Facts about the platform that the findings rely on

* A tag of an action can be moved, a full commit SHA cannot. GitHub
  ranks a workflow lockfile above SHA pins. The lockfile does not cover
  reusable workflows. Sources:
  <https://docs.github.com/en/actions/reference/security/secure-use> and
  <https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles>
* A reusable workflow gets an OIDC token with the `sub` of the calling
  repo. The claim `job_workflow_ref` names the called workflow. Source:
  <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-with-reusable-workflows>
* Repos created after 2026-07-15 use the `sub` format
  `repo:OWNER@OWNER-ID/REPO@REPO-ID:ref:refs/heads/BRANCH`. A job with an
  environment gets `repo:OWNER/REPO:environment:NAME`, without the ref.
  Source: <https://docs.github.com/en/actions/reference/security/oidc>
* Renovate waits for passing status checks before it automerges. With
  the default `platformAutomerge=true` the merge is done by GitHub, and
  the Renovate docs ask for required checks on the platform: "the
  platform might merge Renovate PRs even if the repository's tests have
  not started". Source:
  <https://docs.renovatebot.com/configuration-options/#platformautomerge>
* Without `serviceAccountName`, a Flux Kustomization and a HelmRelease
  run "under the cluster admin account". Sources:
  <https://fluxcd.io/flux/components/kustomize/kustomizations/> and
  <https://fluxcd.io/flux/components/helm/helmreleases/>
* `cluster.multitenant: true` in a FluxInstance sets
  `--no-cross-namespace-refs=true`, `--no-remote-bases=true` and
  `--default-service-account`. Source:
  `internal/builder/profiles.go` in
  <https://github.com/controlplaneio-fluxcd/flux-operator>
* Patches in `spec.kustomize.patches` of a FluxInstance apply to the
  objects the operator generates, so to the `flux-system` Kustomization
  and GitRepository. They do not apply to Kustomizations in the synced
  path. Source: <https://fluxoperator.dev/docs/instance/customization/>.
  The second sentence is derived from the docs and the build template,
  no docs sentence states it.
* The k3s network policy controller always accepts traffic from the
  local node to a pod. Sources: `pkg/controllers/netpol/pod.go` in
  <https://github.com/k3s-io/kube-router> and
  <https://kubernetes.io/docs/concepts/services-networking/network-policies/>
* The audit verb of a request comes from the HTTP method. `kubectl exec`,
  `attach` and `port-forward` use WebSockets by default, which is a GET,
  so the audit verb is `get`. Sources: KEP-4006 in
  <https://github.com/kubernetes/enhancements> and
  `staging/src/k8s.io/apiserver/pkg/endpoints/request/requestinfo.go` in
  <https://github.com/kubernetes/kubernetes>
* k3s since v1.37 installs the Gateway API CRDs of the standard channel
  with its own chart `gateway-api-crd`. The set includes `grpcroutes`,
  `tlsroutes`, `tcproutes`, `udproutes` and `listenersets`. Source:
  <https://docs.k3s.io/networking/networking-services#gateway-api>
* A k3s client certificate cannot be revoked without a replacement of
  the cluster CA. Source: <https://docs.k3s.io/cli/certificate>
* A Hetzner Cloud Firewall is stateful and drops all inbound traffic
  that no rule allows. Source:
  <https://docs.hetzner.com/cloud/firewalls/faq>

## Decisions taken during the review

Agreed with the repository owner on 2026-12-19.

| Topic | Decision |
| --- | --- |
| Firewall | A Hetzner Cloud Firewall exists for the VM. It is managed outside this repo. See M7. |
| Apps | No app runs yet. The plan: Flux syncs each app from its own app repo. This repo holds only a minimal reference. See H3. |
| Risks accepted in ADRs | The review challenges them where it sees a security reason. All others are listed in [Accepted risks from ADRs](#accepted-risks-from-adrs). |
| Neighbour repos | Findings whose fix is in another repo are repeated here with all facts. |

## Open decisions

No decision was taken on these. Each row has a recommendation.

| Topic | Recommendation |
| --- | --- |
| H1, role per workflow | Two roles: one for the mirror workflow with the deploy key only, one for the Ansible workflow bound to its workflow file. |
| H2, approval for the root run | GitHub environment with a required reviewer for the `configure` job. |
| H2, signed commits | The owner leans towards signing in future, not decided on 2026-12-20. Needs its own discussion and plan: signature type (SSH or PGP), where the private part is kept, setup per machine, and if Flux should verify commits (H2 step 5). Until then the ruleset of H2 step 1 goes without that rule. |
| H2, automerge | No automerge for updates that run as root or with cluster-admin. A release age of some days for the rest. |
| H3, trust model for app repos | Flux lockdown with one service account per app namespace. |
| M5, version ranges | Ranges per minor for Istio and Flux Operator, Renovate proposes the next minor. Needs a new ADR. |
| M5, remote URLs | Copy the upstream files into the repo again. Needs a new ADR that amends ADR-0018. |
| M7, firewall as code | Manage the firewall with OpenTofu in one of the infra repos and name it in the runbook. |
| M10, alert target | One receiver for Flux alerts and one outside check for HTTPS and certificate expiry. |
| L4, egress | A generated egress policy that blocks the link-local range. |

## Finding index

| ID | Severity | Title | Other review |
| --- | --- | --- | --- |
| H1 | High | Code from movable refs runs with the pipeline role | repo M3, repo M6 |
| H2 | High | A push to `main` is root on every node and Renovate merges into it | repo H3 |
| H3 | High | App repos will run with cluster-admin | new |
| M1 | Medium | The admission policy of the shared Gateway can be bypassed | new |
| M2 | Medium | The audit policy drops exec, attach, port-forward and Secret reads | new |
| M3 | Medium | The pipeline role can read the age keys | repo L1 |
| M4 | Medium | SSH key revocation is not implemented | new |
| M5 | Medium | Flux follows unverified version ranges and remote URLs | new |
| M6 | Medium | Service types and `externalIPs` are not limited | new |
| M7 | Medium | The firewall is outside the repo and outside the runbook | new |
| M8 | Medium | Install scripts from movable URLs run as root | new |
| M9 | Medium | The JWKS path controls AWS access and does not deploy | new |
| M10 | Medium | No alerting, logs stay on the node | new |
| L1 | Low | sshd options | new |
| L2 | Low | Workflow hardening | new |
| L3 | Low | Checks are thin | new |
| L4 | Low | Egress, metadata service and mesh policy | new |
| L5 | Low | Helm release settings | new |
| L6 | Low | pod-identity-webhook details | new |
| L7 | Low | CAA records and wildcard DNS | new |
| L8 | Low | Items of the CIS guide that ADR-0022 does not name | new |
| L9 | Low | Secret handling details | new |
| L10 | Low | Docs and cleanup | new |
| L11 | Low | Backups and restore | new |

## High findings

### H1 Code from movable refs runs with the pipeline role

Where:

* `.github/workflows/ansible.yml:37`, `40`, `43`
* `.github/workflows/mirror.yml:13-16`
* `.github/workflows/pre-commit.yml:18`, `24`
* `build-helper-scripts/.github/workflows/mirror.yml:48`, `54-57`, `60`,
  `66`
* `git-repo-mgmt/modules/repos/aws_iam.tf:20-30`, trust conditions
* `git-repo-mgmt/modules/repos/aws_iam.tf:138-160`, SSM read on
  `/projects/k8s-mgmt/*`

Problem: the trust policy of `GitHubOIDC-k8s-mgmt-ResourceAccess`
compares `aud` and `sub` only. Every job of every workflow on `main` of
this repo can assume the role. The role can read all of
`/projects/k8s-mgmt/*`. That is the pipeline SSH private key, which is
root on every node through passwordless sudo, and the age private key of
every cluster, see M3.

Code that runs in such a job, and who can change it:

| File | Ref | Runs with |
| --- | --- | --- |
| `ansible.yml` | `actions/checkout@v7` | OIDC token of the job |
| `ansible.yml` | `go-task/setup-task@v2`, installs Task `3.x` | OIDC token of the job |
| `ansible.yml` | `aws-actions/configure-aws-credentials@v6` | OIDC token of the job |
| `mirror.yml` | `wombelix/build-helper-scripts/.github/workflows/mirror.yml@main` | pipeline role |
| reusable mirror workflow | `actions/checkout@v7`, `aws-actions/configure-aws-credentials@v6` | pipeline role |
| reusable mirror workflow | `wombelix/params2env@main` | pipeline role |
| reusable mirror workflow | checkout of the default branch of `build-helper-scripts`, then `source git-mirror.sh` | pipeline role |
| `pre-commit.yml` | `wombelix/build-helper-scripts/.github/actions/pre-commit@main` | read-only token, no OIDC |

Whoever can move one of the refs in the first seven rows runs code that
can read the SSH private key. The mirror job only needs the shared deploy
key under `/projects/_git-deploy-key/`. It gets the node access on top,
because it uses the same role. This is repo M3 and repo M6 for this repo.

Fix plan:

1. Pin every action in the three workflows to a full commit SHA, with
   the version as comment. Renovate does this with the preset
   `helpers:pinGitHubActionDigests`. It is part of
   `config:best-practices`, not of `config:recommended`
   (`renovate.json5:6`). The preset matches the dep types `action` and
   `workflow`. Not verified: that it also pins a reusable workflow that
   is referenced with `@main`.
2. Pin the reusable mirror workflow and the pre-commit action to a
   commit SHA in `mirror.yml:13` and `pre-commit.yml:24`.
3. In `build-helper-scripts`: pin the actions, pin
   `wombelix/params2env`, and check out the same commit as the workflow
   in the second checkout. A pin in the callers does not pin
   `git-mirror.sh`. This is repo M6 steps 2 to 4.
4. Set `checksum` and a fixed `version` for `go-task/setup-task`. The
   action has both inputs. Source:
   <https://github.com/go-task/setup-task>
5. Split the role in `git-repo-mgmt`. A mirror role can read
   `/projects/_git-deploy-key/*` only and is bound to the mirror
   workflow:

   ```hcl
   condition {
     test     = "StringEquals"
     variable = "token.actions.githubusercontent.com:job_workflow_ref"
     values   = ["wombelix/build-helper-scripts/.github/workflows/mirror.yml@refs/heads/main"]
   }
   ```

   The role for the Ansible workflow keeps the SSM read and is bound to
   `ansible.yml`. Not verified: the value of `job_workflow_ref` for a
   job that is not a reusable workflow, and the value after step 2, when
   the caller pins a SHA. Read both with open check C2 first.
6. M3, so that the Ansible role cannot read the age keys.

What stays after this fix: the pinned actions still run with the role.
A pin moves the trust to the reviewed commit of each action.

Sources: the first three entries in
[Facts about the platform](#facts-about-the-platform-that-the-findings-rely-on).
Condition keys:
<https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html>

### H2 A push to main is root on every node and Renovate merges into it

Where:

* `.github/workflows/ansible.yml:7-16`, trigger
* `.github/workflows/ansible.yml:64-65`, `task site` as `k8s-mgmt`
* `clusters/lab-wombacher-dev/flux-instance.yaml:27-31`, sync of `main`
* `renovate.json5:27-31`, automerge
* `.github/workflows/pre-commit.yml`, the only check

Problem:

* The workflow runs the playbooks as an account with passwordless sudo,
  on every push to `main` that matches the path filter. There is no
  approval step.
* Flux applies every commit on `main` with cluster-admin. The README
  states a sync every minute.
* The repo defines no rule for `main`. Rulesets and branch protection
  are GitHub settings, managed in `git-repo-mgmt`. Repo H3 found none
  for any repo. The state today is open check C1.
* Renovate merges minor, patch and digest updates without a person.
  ADR-0019 accepts this and names the pre-commit check as the test.

New facts from this review:

* The path filter includes `.github/workflows/ansible.yml` and
  `collections/requirements.yml`. A merged update of an action in that
  file, or of `ansible.posix`, starts the root run with the new code.
* A merged update of system-upgrade-controller or pod-identity-webhook
  reaches the cluster through Flux. Both are `0.x` releases. ADR-0019
  already notes that a `0.x` minor bump merges on its own.
* The pre-commit check lints files. It does not render or test the
  manifests, see L3. A green check says little about an update.
* With `platformAutomerge=true`, the default, GitHub does the merge.
  Without required status checks on `main`, the Renovate docs warn that
  a pull request can merge before the checks ran. Not verified: whether
  GitHub offers auto-merge at all on a repo without branch rules.
* Renovate has `minimumReleaseAge`. It keeps an update back until the
  release has a set age. It is not set here. For a tag that was moved
  to a new commit the age check may pass at once, so it does not
  replace SHA pins.
* Flux can verify signed commits on the sync source. The FluxInstance
  has no field for it, the documented way is a patch with
  `target: kind: GitRepository`. PGP and SSH signatures are supported.
  Not verified: how commits signed by GitHub itself are handled, for
  example merge commits and Renovate commits.

Fix plan:

1. Run open check C1. Then repo H3 for this repo: a ruleset on `main`
   in `git-repo-mgmt` with no force push, no deletion and the required
   status check `pre-commit`. Keep the bypass list empty.

   The rule "signed commits" is a separate decision, see
   [Open decisions](#open-decisions). Precondition for it: commit
   signing is set up on every machine that pushes to `main`. Open check
   C14 found 126 of 128 commits of the owner on `main` without a
   signature. With the rule active, such a push is refused. The
   Renovate commits are signed by GitHub and pass. Add the rule to the
   ruleset only after the decision and the setup.
2. H1, pin every ref.
3. Change `renovate.json5`. Draft:

   ```json5
   packageRules: [
     {
       matchUpdateTypes: ['minor', 'patch', 'digest'],
       automerge: true,
       minimumReleaseAge: '7 days',
     },
     {
       // Run as root or with cluster-admin, a person reviews them
       matchManagers: ['github-actions', 'ansible-galaxy', 'custom.regex'],
       automerge: false,
     },
   ]
   ```

   The number of days is a decision, the Renovate presets use 3 days.
   Not verified: the manager name `custom.regex` in `matchManagers` for
   the two custom managers. The validator hook checks the config.
4. To consider: a GitHub environment with a required reviewer for the
   `configure` job. Required reviewers are available for public repos
   on the free plan. The `sub` then changes to
   `repo:wombelix/k8s-mgmt:environment:<name>`, so the trust policy in
   `git-repo-mgmt` needs that value. The ref is no longer part of
   `sub`, so limit the environment to the branch `main`. With one
   maintainer this is a confirm step after a look at the diff.
5. To consider: commit verification in Flux. Draft for
   `flux-instance.yaml`, from the Flux Operator docs:

   ```yaml
   - patch: |
       - op: add
         path: /spec/verify
         value:
           mode: HEAD
           secretRef:
             name: git-signing-keys
     target:
       kind: GitRepository
   ```

   It only helps if the trusted keys are yours alone. If the GitHub key
   for web commits must be trusted for Renovate merges, the gain is
   small. Decide after step 1.

What stays after this fix: a reviewed push still controls the nodes and
the clusters. That is the purpose of the repo.

Sources: <https://docs.renovatebot.com/key-concepts/automerge/>,
<https://docs.renovatebot.com/key-concepts/minimum-release-age/>,
<https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets>,
<https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments>,
<https://fluxcd.io/flux/components/source/gitrepositories/>,
<https://fluxoperator.dev/docs/instance/customization/>

### H3 App repos will run with cluster-admin

Where:

* `clusters/lab-wombacher-dev/flux-instance.yaml:24`,
  `multitenant: false`
* `README.md:265-324`, "Add an app"
* ADR-0025 and ADR-0026, "A new app needs no change in this repo"

Problem: no app runs yet. The plan is that Flux syncs each app from its
own repo. With `multitenant: false`, a Kustomization or HelmRelease
without `serviceAccountName` runs as cluster-admin. A push to an app
repo can then do everything in the cluster:

* label its namespace `pod-security.kubernetes.io/enforce: privileged`
  and start a privileged pod, which is root on the node
* change or delete the admission policy of M1, the Kyverno policy and
  every NetworkPolicy
* read every Secret, the `sops-age` Secret included

Pod Security, the generated NetworkPolicy, the admission policy and the
STRICT mesh policy then protect against mistakes only. Every app repo
becomes one more way to cluster-admin, with its own workflows, its own
Renovate config and its own branch rules.

The Flux objects for an app repo, a GitRepository and a Kustomization,
must also come from somewhere. Applied by hand they are state outside
Git. Created from this repo they are a change here per app, which the
README rules out today.

Options:

1. Lockdown. Set `cluster.multitenant: true`. Each app gets a namespace,
   a ServiceAccount with a RoleBinding to `admin` in that namespace, a
   GitRepository and a Kustomization with that ServiceAccount. These few
   objects are in this repo, one file per app in the cluster folder. All
   other objects of the app stay in the app repo. The in-cluster
   controls then hold against an app repo.
2. Same trust for all repos. Keep `multitenant: false` and write an ADR
   that says so: every app repo has the same rules on `main` as this
   repo, and the in-cluster controls are a safety net against mistakes.

Recommendation: option 1. Facts to know for it:

* Lockdown also sets `--no-remote-bases=true`. The kustomizations of
  system-upgrade-controller and pod-identity-webhook use remote URLs
  and stop to build. M5 step 3 is then required.
* Lockdown sets a default service account for all Kustomizations and
  HelmReleases without `serviceAccountName`, the ones in
  `infrastructure/` and `clusters/` included. Not verified: what these
  need under lockdown. Read
  <https://fluxcd.io/flux/installation/configuration/multitenancy/>
  first.
* The role `admin` cannot create cluster-scoped objects or change the
  namespace labels. Not verified: that it covers the Gateway API,
  cert-manager and Istio objects an app needs. These API groups may
  need an aggregated ClusterRole.
* ADR-0025 and ADR-0026 state that a new app needs no change here. A
  new ADR must amend that.

Take this decision before the first app is added. M1, M6 and L4 assume
that a namespace owner is less trusted than the cluster owner. Under
option 2 they drop to Low.

Sources: <https://fluxoperator.dev/docs/crd/fluxinstance/>,
<https://kubernetes.io/docs/concepts/security/rbac-good-practices/#namespace-modification>
and the Flux entries in
[Facts about the platform](#facts-about-the-platform-that-the-findings-rely-on).

## Medium findings

### M1 The admission policy of the shared Gateway can be bypassed

Where:

* `infrastructure/istio-ingress/admission-policy.yaml:15-19`, match
* `infrastructure/istio-ingress/admission-policy.yaml:23-30`, route rule
* `infrastructure/istio-ingress/admission-policy.yaml:32-35`,
  ListenerSet rule
* `infrastructure/istio-ingress/gateway.yaml:16-18`, `26-28`

Problem: ADR-0026 states that only challenge routes of cert-manager may
attach to the shared Gateway and that no app serves plain HTTP. Four
ways around the policy:

1. The label. The exception for cert-manager tests that the label key
   `acme.cert-manager.io/http01-solver` exists. Labels are free to set.
   An HTTPRoute with that label attaches to port 80 from any namespace,
   for any host name.
2. GRPCRoute. The policy matches `httproutes` and `listenersets` only.
   A listener with protocol HTTP and without `allowedRoutes.kinds`
   accepts HTTPRoute and GRPCRoute, in the spec and in Istio. k3s
   installs the GRPCRoute CRD. A GRPCRoute from any namespace attaches
   to port 80 and is never checked.
3. Ports. A ListenerSet may use any port from 1 to 65535. Istio adds
   each new port to the Service of the gateway. The policy checks the
   protocol only. An app can open any port on the shared gateway. From
   outside, the firewall of M7 is then the only control.
4. Catch-all. A listener without `hostname` matches all host names. The
   first ListenerSet with such a listener on 443 gets every request
   that no other listener claims.

That any namespace can claim any host name first is accepted in
ADR-0026 and stays.

Fix plan:

1. Limit the route kinds on the listener in `gateway.yaml`:

   ```yaml
   allowedRoutes:
     kinds:
       - kind: HTTPRoute
     namespaces:
       from: All
   ```

2. Bind the exception to the identity of cert-manager. Replace the
   label line of the first expression:

   ```yaml
   request.userInfo.username == 'system:serviceaccount:cert-manager:cert-manager' ||
   ```

   The name follows from the chart helper with the release name
   `cert-manager`. Confirm it with open check C8.
3. Limit port and host name in the second expression:

   ```yaml
   object.spec.listeners.all(l,
     l.protocol == 'HTTPS' && l.port == 443 && has(l.hostname))
   ```

4. Test with open check C7 before and after.

Not verified: that a route without host names always loses against a
challenge route in Istio. The spec ranks by matching host name and by
Exact path. cert-manager uses an Exact path.

Sources: `apis/v1/gateway_types.go`, `apis/v1/grpcroute_types.go` and
`apis/v1/listenerset_types.go` in
<https://github.com/kubernetes-sigs/gateway-api>,
`pilot/pkg/config/kube/gatewaycommon/conversion.go` and
`deploymentcontroller.go` in <https://github.com/istio/istio>,
`pkg/issuer/acme/http/httproute.go` in
<https://github.com/cert-manager/cert-manager>,
<https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/>

### M2 The audit policy drops exec, attach, port-forward and Secret reads

Where: `ansible/node.yml:181-204`, rules in lines 189-199.

Problem: the first rule sets the level `None` for the verbs `get`,
`list` and `watch`. The first matching rule wins.

* `kubectl exec`, `attach` and `port-forward` use WebSockets by default
  since kubectl 1.31. The request is a GET, the audit verb is `get`.
  These events are dropped. A shell in a pod leaves no trace in the
  audit log.
* Every read of a Secret is dropped too. Who read the `sops-age` Secret
  or a TLS key cannot be answered.

The README states that the log "holds writes only". For Secret reads
that is by design. For exec it is not, exec changes state in a pod.

Fix plan: put one rule in front of the `None` rule. Draft:

```yaml
rules:
  - level: Metadata
    resources:
      - group: ""
        resources:
          - pods/exec
          - pods/attach
          - pods/portforward
          - secrets
  - level: None
    verbs: ["get", "list", "watch"]
```

The change restarts k3s through the handler. Watch the size of the log
for some days. Controllers watch Secrets, and a watch is one event per
connection. If the volume is too high, limit the `secrets` entry to the
verb `get`. Test with open check C9.

Sources: <https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/>
and the audit entry in
[Facts about the platform](#facts-about-the-platform-that-the-findings-rely-on).
That the `None` rule matches exec events is derived from these sources,
no docs sentence states it.

### M3 The pipeline role can read the age keys

Where:

* `git-repo-mgmt/modules/repos/locals.tf:72-73`, resource
  `parameter/projects/k8s-mgmt/*`
* `git-repo-mgmt/modules/repos/aws_iam.tf:138-160`, `ssm_read`
* `git-repo-mgmt/modules/repos/aws_iam.tf:197-216`, `kms:Decrypt`
  through the deploy key feature
* `Taskfile.yml:44`, `README.md:226`, `.params2env.yaml:16-19`

Problem: the age private keys are stored under
`/projects/k8s-mgmt/<host>/`. The `*` in an IAM resource also matches
`/`, so the pipeline role can read them. It can decrypt them, because
the deploy key feature grants `kms:Decrypt` on the one shared KMS key
without condition. That is repo L1.

The pipeline never uses an age key. ADR-0015 keeps `task secret`
manual. ADR-0010 wants a leaked key to expose one cluster only. The
pipeline role reaches the age keys of all clusters at once. Everything that
runs with the role, see H1, can decrypt every secret in Git.

Fix plan:

1. Move the age keys to a path outside `/projects/k8s-mgmt/`, for
   example `/clusters/<host>/age-private-key`. Only the SSO admin role
   reads there.
2. Change `Taskfile.yml:44`, the README section "Create an age key" and
   the paths in `.params2env.yaml`, or drop them there, see L9.
3. Create the new parameters, run `task secret`, then delete the old
   ones.
4. Rotate the age key of `lab.wombacher.dev` once, with the README
   runbook. The old one was readable by every past run of both
   workflows.
5. Repo L1 in `git-repo-mgmt` adds a condition to `kms:Decrypt`.

Test with open check C5. It must end with access denied after the fix.

### M4 SSH key revocation is not implemented

Where:

* `ansible/bootstrap.yml:16-42`, accounts, keys and sudo
* `ansible/node.yml`, no task for accounts or keys
* `ansible/inventory.yml:17-19`, `admin_users`
* `docs/adr/0004-admin-accounts-per-ssh-key.md`, Consequences

Problem: ADR-0004 states "Revoking one key means removing one file and
rerunning the site playbook". The site playbook does not manage
accounts or keys. Only `bootstrap.yml` does, and it runs after a rebuild
only.

* A changed public key in `ansible/files/` reaches no node.
* An account that is removed from `admin_users` stays on the node, with
  its key and its sudo rule. No task removes an account.
* The pipeline key is the same on all hosts and has no rotation path. A
  new key version in `git-repo-mgmt` (`aws_ssh_key_version`) changes
  the parameter at once. The pipeline then fails on every host until
  the new public key is there, and the pipeline cannot bring it there.
* The SSH key that Hetzner puts into the root account stays in
  `/root/.ssh/authorized_keys`. Root login is off in sshd, so it is not
  usable today.

Fix plan:

1. Move the three account tasks into `ansible/tasks/admin-users.yml`.
   Import the file with `import_tasks` in `bootstrap.yml` and in
   `node.yml`. ADR-0003 rules out a playbook import, a task file works
   for both users.
2. Add a list `retired_users` to the inventory. One task removes these
   accounts with `state: absent` and `remove: true`, a second one
   removes their sudoers file.
3. For a rotation of the pipeline key, its key file must hold the old
   and the new public key for one run. `authorized_key` with
   `exclusive: true` accepts several keys in one `key` value, separated
   by newlines. Write the steps into the README.
4. Fix the sentence in ADR-0004 or keep it, once step 1 is done.

A wrong key file can lock out the account that runs the play. The
`wombelix` account stays as second way in, and the Hetzner console as
third.

Source:
<https://docs.ansible.com/ansible/latest/collections/ansible/posix/authorized_key_module.html>

### M5 Flux follows unverified version ranges and remote URLs

Where:

* `clusters/lab-wombacher-dev/flux-operator.yaml:15`, `version: "*"`
* `clusters/lab-wombacher-dev/flux-instance.yaml:15`, `2.x`
* `infrastructure/cert-manager/cert-manager.yaml:26`, `1.x`
* `infrastructure/istio/istio.yaml:22`, `36`, `50`, `64`, `1.x`
* `infrastructure/istio/istio.yaml:92-93`, `131-132`, `174-175`,
  `dependsOn`
* `infrastructure/kyverno/kyverno.yaml:26`, `3.x`
* `infrastructure/system-upgrade/kustomization.yaml:10-11`
* `infrastructure/pod-identity-webhook/kustomization.yaml:13-16`

Problem: ADR-0009, ADR-0017, ADR-0023 and ADR-0025 decide that Flux
follows every release of a major version. The security side of that
decision:

* A new chart version is applied at the next interval. There is no
  check, no delay and no signature test. All five projects run with
  cluster-admin or with privileged pods. A bad or hostile release
  reaches the cluster within 24 hours, Flux Operator within 30 minutes.
* `version: "*"` for Flux Operator also crosses major versions. The
  migration guide uses `*`, it gives no advice on pins.
* None of the OCIRepositories sets `spec.verify`. Flux supports cosign
  and notation there.
* Istio supports an in-place upgrade over one minor version only. A
  HelmRelease upgrade is in place. The range `1.x` takes the newest
  release. If Flux is down or stuck for one Istio release cycle, the
  next upgrade skips a minor.
* Istio wants the order base, istiod, CNI, ztunnel for an upgrade. The
  four OCIRepositories update on their own. Not verified: that
  `dependsOn` holds back the upgrade of a release while the release it
  depends on has a newer version waiting.
* The two kustomizations with remote URLs take the content from GitHub
  at every build. A tag or a release file can be replaced. ADR-0018
  accepts this. The Flux security page asks for
  `--no-remote-bases=true`.
* The image of pod-identity-webhook is pinned by tag, with
  `imagePullPolicy: Always`. The Plan uses `rancher/k3s-upgrade` with
  the version from the stable channel, accepted in ADR-0013.

State of chart signatures:

| Chart | Signature | Use with Flux |
| --- | --- | --- |
| Kyverno | cosign keyless, identity `.github/workflows/helm-release.yaml@refs/tags/*`, issuer `https://token.actions.githubusercontent.com` | signatures are in `ghcr.io/kyverno/signatures`. Not verified: that Flux reads a separate signature repo |
| cert-manager | cosign with a key, public key file `cert-manager-pubkey-2021-09-20.pem` | `verify.secretRef` with that key. Not verified: no user docs for the chart signature |
| Istio | none found, issue 60746 was closed without answer | not possible |
| Flux Operator | not verified. Images and the manifests artifact are signed, the release workflow has no step for the chart | test with open check C11 |

Fix plan, each step on its own:

1. Narrow the ranges for Istio to one minor, for example `1.32.x`, and
   let Renovate propose the next minor. Do the same for Flux Operator
   with one major. Not verified: that the Renovate `flux` manager
   updates `ref.semver`. Its docs name `tag` and `digest` only. A regex
   manager like the two in `renovate.json5` works for any string. This
   changes ADR-0009 and ADR-0023 and needs a new ADR.
2. Add `spec.verify` where open check C11 shows a signature that Flux
   can read. Draft for Kyverno:

   ```yaml
   verify:
     provider: cosign
     matchOIDCIdentity:
       - issuer: "^https://token\\.actions\\.githubusercontent\\.com$"
         subject: "^https://github\\.com/kyverno/kyverno/\\.github/workflows/helm-release\\.yaml@refs/tags/.*$"
   ```

3. Copy the upstream files of system-upgrade-controller and
   pod-identity-webhook into the repo again. A Renovate pull request
   then bumps the version string only, and a person refreshes the
   files. A Task command for the download keeps that step small. This
   reverses ADR-0018 and needs a new ADR. It is required for H3
   option 1.
4. Pin the image of pod-identity-webhook by digest. The Renovate
   `kustomize` manager supports a `digest` field in `images`.

Sources: <https://fluxcd.io/flux/components/source/ocirepositories/>,
<https://fluxoperator.dev/docs/guides/migration/>,
<https://istio.io/latest/docs/setup/upgrade/in-place/>,
<https://istio.io/latest/docs/ambient/upgrade/helm/>,
<https://fluxcd.io/flux/security/best-practices/>,
<https://kyverno.io/docs/security/>,
<https://cert-manager.io/docs/installation/code-signing/>,
<https://docs.renovatebot.com/modules/manager/flux/>

### M6 Service types and externalIPs are not limited

Where: no file. `ansible/node.yml:228-229` disables Traefik only,
ServiceLB stays on.

Problem:

* ServiceLB watches every Service of type LoadBalancer, in every
  namespace, and opens its ports as host ports on the node.
* Every namespace can create NodePort Services in 30000 to 32767.
* Every namespace can set `spec.externalIPs`. The admission plugin
  `DenyServiceExternalIPs` is off by default. The field allows to take
  over traffic for an address, see CVE-2020-8554.

An app can so publish a port next to the shared gateway, without TLS
and without the admission policy of M1. From outside, the firewall of
M7 is the only control. Not verified: that the generated NetworkPolicy
blocks this traffic. For a NodePort the source address is rewritten to
a node address, and traffic from the node is always accepted. The
Kubernetes docs call the result for such traffic "not defined". Test
with open check C12.

Fix plan: one more ValidatingAdmissionPolicy next to the one of M1.
Draft:

```yaml
matchConstraints:
  resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["services"]
validations:
  - expression: >-
      object.metadata.namespace in ['istio-ingress', 'kube-system'] ||
      !has(object.spec.type) ||
      object.spec.type in ['ClusterIP', 'ExternalName']
    message: "Only the ingress gateway may use NodePort or LoadBalancer"
  - expression: >-
      !has(object.spec.externalIPs) || size(object.spec.externalIPs) == 0
    message: "externalIPs is not allowed"
```

No official example for such a policy exists. Check it with
`kubectl apply --dry-run=server` and a test Service.

Sources:
<https://docs.k3s.io/networking/networking-services#how-servicelb-works>,
<https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#denyserviceexternalips>,
<https://kubernetes.io/docs/tutorials/services/source-ip/>

### M7 The firewall is outside the repo and outside the runbook

Where: `README.md:129-152`, "Add a cluster", and `README.md:154-201`,
"New or rebuilt VM". No file defines a firewall.

Problem: a Hetzner Cloud Firewall exists for the VM, managed by hand.
Its rules are not written down in any repo that was read.

* The runbook for a new cluster has no firewall step. A new VM starts
  without a filter, unless the firewall is applied by a label.
* The k3s docs warn: "The VXLAN port on nodes should not be exposed to
  the world as it opens up your cluster network to be accessed by
  anyone." That is UDP 8472. Not verified: that a single node listens
  on that port on its public address.
* The kubelet port 10250, the NodePort range, extra ports from M1 and
  ports from M6 depend on this one control.
* ADR-0022 lists the open API port as accepted and does not name the
  firewall at all.

Fix plan:

1. Run open check C3 and write the rules into this file.
2. Target rule set, inbound, for IPv4 and IPv6: TCP 22, 80, 443 and
   6443, plus ICMP. Nothing else. No outbound rules, one outbound rule
   switches that direction to deny by default.
3. Manage the firewall as code. The repos already use OpenTofu.
   Not verified: the resource names and arguments of the `hcloud`
   provider. Read its docs first. This adds a Hetzner API token to a
   pipeline and is a decision.
4. Until then: add the firewall to step 1 of "Add a cluster" and name
   it in the README section "Kubernetes API".
5. Add the firewall to ADR-0022 with a new ADR, or fix its wording.

Sources: <https://docs.k3s.io/installation/requirements>,
<https://docs.hetzner.com/cloud/firewalls/overview>

### M8 Install scripts from movable URLs run as root

Where:

* `ansible/node.yml:257-271`, `https://get.k3s.io`
* `ansible/cluster.yml:32-44`, `get-helm-4` from the branch `main`
* `ansible/cluster.yml:56-64`, `helm install` without version

Problem:

* Both scripts are downloaded without `checksum` and run as root. TLS
  to the host is the only check of the script.
* The helm script verifies the tarball with a checksum from the same
  host as the tarball. Signature checks are off by default
  (`VERIFY_SIGNATURES`). The k3s script does the same for the binary.
  A checksum from the same host finds transfer errors, not a changed
  file on the host.
* ADR-0008 states that the script "checks the checksum of the
  download". That is correct and gives less than it reads.
* `get_url` without `force` never refreshes an existing file. Both
  scripts stay in `/usr/local/bin` with mode 0755.
* helm is installed once and never updated. A root-owned binary that
  talks to the cluster API stays on the node for the lifetime of the
  VM. It is used for one install and one status check.
* The Flux Operator chart is installed in the newest version, without
  a signature check, see M5.

The scripts run once per VM. The window is the time of the first
`task site` run.

Fix plan:

1. helm: take the script from a release tag and set its checksum and
   the helm version. Draft:

   ```yaml
   - name: Download helm install script
     ansible.builtin.get_url:
       url: "https://raw.githubusercontent.com/helm/helm/{{ helm_version }}/scripts/get-helm-4"
       checksum: "sha256:{{ helm_script_sha256 }}"
       dest: /usr/local/bin/get-helm-4.sh
       owner: root
       group: root
       mode: '0755'
   ```

   Pass `DESIRED_VERSION: "{{ helm_version }}"` in `environment` of the
   install task. A regex manager in `renovate.json5` can bump the
   version, the checksum is then set by hand.
2. Remove helm and both scripts at the end of `cluster.yml` with
   `ansible.builtin.file` and `state: absent`. Change the task "Check
   the Flux Operator release" to a check that needs no helm, for
   example `k3s kubectl get deployment flux-operator`. helm is then
   installed only when the operator is missing.
3. k3s: the same pattern works with
   `https://raw.githubusercontent.com/k3s-io/k3s/<tag>/install.sh`. The
   k3s repo holds `install.sh.sha256sum`. No k3s doc tells users to
   verify the script, so this step goes beyond the documented way. The
   gain is small, the script still downloads the binary from the
   channel. To decide.

Sources: <https://helm.sh/docs/intro/install/>, the script at
<https://github.com/helm/helm/blob/main/scripts/get-helm-4>,
<https://github.com/k3s-io/k3s/blob/main/install.sh>,
<https://docs.ansible.com/ansible/latest/collections/ansible/builtin/get_url_module.html>

### M9 The JWKS path controls AWS access and does not deploy

Where:

* `domain-mgmt/workers_wombacher_dev.tf:6-20`, Worker with the static
  files
* `domain-mgmt/static/oidc.wombacher.dev/lab-wombacher-dev/`
* `domain-mgmt/.github/workflows/opentofu.yml:8-17`, trigger and paths
* `domain-mgmt/.github/workflows/opentofu.yml:31`, `34`, `37`
* `README.md:168-184`, step 8 of "New or rebuilt VM"

Problem, trust: AWS trusts the JWKS that `oidc.wombacher.dev` serves.
Whoever can change that file can add an own key, sign a token for any
ServiceAccount of the cluster and assume every AWS role that trusts the
issuer. That is:

* a push to `main` of `domain-mgmt`, which applies without approval
* a moved ref in its workflow: `actions/checkout@v4`,
  `wombelix/build-helper-scripts/.github/actions/load-ssm-secrets@main`
  and `opentofu/setup-opentofu@v1`
* the Cloudflare API token in `/projects/domain-mgmt/` and the
  Cloudflare account

ADR-0020 covers the private signing key, which stays on the node. It
does not name the publish path as a root of trust.

Problem, function: the path filter of the workflow lists `*.tf`, the
lock files, `.params2env.yaml` and the workflow file. `static/**` is
missing. A commit that changes only the JWKS, as in README step 8, does
not start the pipeline. The README says "After the domain-mgmt pipeline
ran". After a rebuild, pods get no AWS credentials until someone starts
the workflow by hand.

Fix plan, in `domain-mgmt`:

1. Add `static/**` to the paths in `opentofu.yml`. Not verified: that
   the Cloudflare provider sees a changed file in the `assets`
   directory as a change of the Worker. Test with one JWKS commit and
   the two `curl` commands of README step 8.
2. Pin the three refs, as in H1.
3. Repo H3 for `domain-mgmt`: rules on `main`.
4. Look up scope and expiry of the Cloudflare token. It needs DNS and
   Workers for the zones of that repo, nothing else.

In this repo: add one line to the README section "AWS roles for pods"
that names `domain-mgmt` as part of the trust chain. Every role trust
policy must compare `aud` and `sub` with `StringEquals`, as the README
example does.

### M10 No alerting, logs stay on the node

Where: no file. `clusters/lab-wombacher-dev/flux-instance.yaml:21`
installs the notification-controller, no Provider or Alert exists.

Problem: everything updates on its own, every night, and nothing
reports a failure.

* A failed Flux reconciliation, for example after a chart upgrade, is
  visible only with `kubectl`.
* A failed unattended-upgrades run or a failed k3s upgrade Job is
  visible only on the node. Mail is not set up.
* A certificate that cannot renew is noticed by users.
* The audit log and the journal are on the node only. ADR-0022 accepts
  that root on the VM can change the audit log. After a break-in there
  is no copy.

Fix plan:

1. Flux: a `Provider` and an `Alert` with `eventSeverity: error` for
   the kinds GitRepository, Kustomization and HelmRelease in the
   cluster folder. The address of the receiver is a secret and goes
   into a `*.sops.yaml` file there. The receiver is a decision.
2. One check from outside for HTTPS on the node and for the expiry
   date of one certificate. The tool is a decision.
3. unattended-upgrades can send mail with `Unattended-Upgrade::Mail`
   and `MailReport "only-on-error"`. It needs a package that provides
   `mailx` and a relay. To decide, the outside check may be enough.
4. To consider later: a log target outside the node.

Sources: <https://fluxcd.io/flux/monitoring/alerts/>,
`data/50unattended-upgrades.Debian` in the Debian package
`unattended-upgrades` 2.12

## Low findings

### L1 sshd options

Where: `ansible/node.yml:45-55`.

The play sets `PermitRootLogin no` and `PasswordAuthentication no`.
ADR-0004 decides for these two and against a hardening collection.
Debian 13 sets `KbdInteractiveAuthentication no` and `UsePAM yes` in its
packaged config, and OpenSSH 10.0 has `PerSourcePenalties` on by
default. Options that stay at a weaker value:

* `X11Forwarding yes`, set by the Debian config. Not needed on a node.
* `AllowUsers` is not set. Every account with a key may log in. A line
  with the two admin accounts makes the list explicit.
* `MaxAuthTries` is 6, `LoginGraceTime` is 120 seconds. The dev-sec
  baseline uses 2 and 30 seconds.
* `AllowAgentForwarding` and `AllowTcpForwarding` are on. The sshd man
  page notes that turning them off gains nothing for users with a
  shell. Leave them.

Draft for the file content:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
X11Forwarding no
AllowUsers wombelix k8s-mgmt
MaxAuthTries 3
```

Build the `AllowUsers` line from `admin_users`. A wrong line locks out
all accounts, and `sshd -t` does not catch a wrong name. Test with a
second open session.

Other points:

* The file name `10-hardening.conf` wins over a `50-cloud-init.conf`,
  because sshd uses the first value. Open check C4 shows if cloud-init
  wrote such a file.
* The personal key in `ansible/files/wombelix.pub` is RSA 3072.
  OpenSSH 10 accepts it and has no plan to drop RSA with SHA-2. A FIDO
  key (`sk-ssh-ed25519`) needs a touch per login and is an option for
  the personal account.

Sources:
<https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html>,
`debian/patches/debian-config.patch` in the Debian package `openssh`
1:10.0p1-7, <https://github.com/dev-sec/ssh-baseline>

### L2 Workflow hardening

Where: `.github/workflows/ansible.yml`.

* No `timeout-minutes` on the job. A hung SSH connection holds the
  concurrency group for six hours.
* `actions/checkout` keeps its token for later steps by default. Set
  `persist-credentials: false`. The playbooks need no Git access.
* `aws-actions/configure-aws-credentials` has the input
  `allowed-account-ids`. Set it to `992382418145`.
* The session lasts one hour by default. The role is needed for one
  SSM read. `role-duration-seconds: 900` is the minimum.
* The SSH key stays in `ssh-agent` until the job ends. `ssh-add -t 1800 -`
  gives it a lifetime.
* Ansible is not installed by the workflow. The runner image has
  `ansible-core` from pipx without a fixed version. `ubuntu-latest`
  moved to Ubuntu 26.04 in November 2026 and had Ansible 2.22.0 on
  2026-11-29. The version that runs as root on the nodes changes with
  the image. Fix: install a fixed `ansible-core` from a requirements
  file that Renovate updates, and name a fixed runner image.
* `go-task/setup-task@v2` installs Task `3.x`, the newest release. See
  H1 step 4.
* The role name comes from `github.event.repository.name`
  (`ansible.yml:45`). A fixed string is easier to read and to search.
* `permissions` is set on workflow level. With one job that is the
  same as job level. Move it to the job when a second job is added.
* The repo is public, so the job logs are public. They show the diff
  of every changed task. No task handles a secret today. Keep it that
  way, or set `no_log` and `diff: false` on such a task.
* zizmor checks workflows for these points and has a pre-commit hook.
  Adding it is a new tool and a decision.

Sources: <https://github.com/actions/checkout>,
<https://github.com/aws-actions/configure-aws-credentials>,
<https://github.com/actions/runner-images>, <https://docs.zizmor.sh/audits/>

### L3 Checks are thin

Where: `.pre-commit-config.yaml`, `.ansible-lint`,
`.github/workflows/pre-commit.yml`.

* No hook renders or validates the manifests. A typo in a HelmRelease
  or a kustomization is found by Flux on the cluster. This check is the
  only test before a Renovate automerge, see H2. A hook that runs
  `kubectl kustomize` on the two group folders finds build errors. A
  schema check, for example with kubeconform, is a new tool and a
  decision.
* No hook stops a Secret that is not encrypted. gitleaks looks for
  known token formats. A hook that fails on a `*.sops.yaml` file
  without a `sops:` block, and on `kind: Secret` in any other file,
  closes that gap.
* The hooks are pinned by tag. pre-commit accepts a commit SHA as
  `rev`. Renovate cannot convert a tag to a SHA, but it keeps a frozen
  `rev` that `pre-commit autoupdate --freeze` wrote.
* `.ansible-lint` sets no profile. All rules except the opt-in ones
  run. `profile: production` makes the target explicit.
* The pipeline applies without a dry run. `task site -- --check --diff`
  as a job on pull requests would show the change before the merge. It
  needs the pipeline role on a pull request, which widens H1. Not
  recommended before H1 and H2 are done.
* The pre-commit workflow runs the hook config of the pull request
  itself. It has a read-only token and no OIDC permission, so this is
  fine. Do not add `id-token: write` to that workflow.

Sources: <https://pre-commit.com/>,
<https://docs.renovatebot.com/modules/manager/pre-commit/>,
`docs/profiles.md` in <https://github.com/ansible/ansible-lint>

### L4 Egress, metadata service and mesh policy

Where: `infrastructure/kyverno-policies/namespace-ingress.yaml:34-61`,
`infrastructure/istio-config/peer-authentication.yaml`,
`infrastructure/istio/istio.yaml:158-166`.

* Egress is open for every pod. ADR-0022 accepts that.
* The Hetzner metadata service answers on `169.254.169.254` without
  authentication. The API reference lists host name, instance ID,
  addresses and private networks. Not verified: that user data is
  served there too, and that a pod reaches the service. Test with open
  check C10. If user data ever holds a secret, every pod can read it.
* A generated egress policy that allows everything except
  `169.254.0.0/16` closes that. Draft for a second `generate` entry or
  a second policy:

  ```yaml
  spec:
    podSelector: {}
    policyTypes:
      - Egress
    egress:
      - to:
          - ipBlock:
              cidr: 0.0.0.0/0
              except:
                - 169.254.0.0/16
          - ipBlock:
              cidr: ::/0
  ```

  Istio ambient uses the link-local address `169.254.7.127` for kubelet
  probes. That is ingress to the pod. Not verified: that an egress
  block of the range does not break probes or DNS. Test in one
  namespace first.
* STRICT mTLS authenticates the peer. It does not decide who may call
  whom. The Istio docs recommend AuthorizationPolicies in a
  default-deny pattern. Today the generated NetworkPolicy does that job
  per namespace, which is enough for the current model.
* A pod with the label `istio.io/dataplane-mode: none` leaves the mesh.
  Whoever can create a pod can set it. The README documents the label
  as opt-out. Under H3 option 1 an admission rule can limit it.
* `excludeNamespaces` in the CNI chart is kept by hand
  (`istio.yaml:148-157`). A forgotten infrastructure namespace joins
  the mesh, which the README names. Not verified: the exact effect of
  this value in ambient mode, the chart has no comment for it.

Sources: <https://docs.hetzner.cloud/reference/cloud#server-metadata>,
<https://istio.io/latest/docs/ambient/usage/networkpolicy/>,
<https://istio.io/latest/docs/ops/best-practices/security/>,
<https://istio.io/latest/docs/ambient/usage/add-workloads/>

### L5 Helm release settings

Where: the HelmReleases in `infrastructure/cert-manager/`,
`infrastructure/istio/` and `infrastructure/kyverno/`.

* Drift detection is off by default. A change made with `kubectl edit`
  to a chart object stays until the next upgrade. The Flux docs show
  `driftDetection: mode: enabled` as recommended setting. Start with
  `warn` and read the events, some charts change their own objects.
* cert-manager runs with chart defaults. Its best practice page says
  the defaults are "designed for backwards compatibility rather than
  for best practice or maximum security". Items that fit one node:
  memory requests and limits per component,
  `--enable-certificates-data-source=false` for the cainjector if no
  webhook needs it (pod-identity-webhook does, check first), and the
  chart's own network policies. Replica counts and disruption budgets
  from that page do not fit a single node.
* No namespace has a ResourceQuota or LimitRange. One app can use up
  the memory of the node. To consider together with H3.
* Istio dual-stack support is Beta, for ambient too. ADR-0023 does not
  name the status.

Sources: <https://fluxcd.io/flux/components/helm/helmreleases/>,
<https://cert-manager.io/docs/installation/best-practice/>,
<https://istio.io/latest/docs/releases/feature-stages/>

### L6 pod-identity-webhook details

Where: `infrastructure/pod-identity-webhook/kustomization.yaml`.

* The rendered Deployment keeps `--namespace=default` and
  `--in-cluster=false` from upstream. The flag `--namespace` belongs to
  the in-cluster mode and has no effect here. A patch that removes it
  avoids the question.
* The upstream ClusterRole grants `create`, `get`, `list` and `watch`
  on CertificateSigningRequests. With cert-manager as issuer the
  webhook needs none of them. A patch can remove the rule.
* The webhook has `failurePolicy: Ignore`. ADR-0021 names the result.
* The Certificate has `isCA: true` from upstream, so the serving
  certificate is its own CA. It works, a leaf certificate from a CA
  Issuer would be cleaner.
* The container has no resource requests, no limits and no probes.
* Upstream publishes no digests and no signatures. For the image pin
  see M5 step 4.

Source: `main.go` and `deploy/` in
<https://github.com/aws/amazon-eks-pod-identity-webhook>

### L7 CAA records and wildcard DNS

Where: `domain-mgmt/records_wombacher_dev.tf` and
`domain-mgmt/domain_wombacher_dev.tf:23`.

* Let's Encrypt supports the CAA parameters `accounturi` and
  `validationmethods` in production. A CAA record for
  `lab.wombacher.dev` with the account URI of the production
  ClusterIssuer and `validationmethods=http-01` limits issuance to
  that one ACME account. The account URI is in the status of the
  ClusterIssuer. A rebuild creates a new ACME account, so the record
  needs an update then. That is one more manual step in the rebuild
  runbook. To decide.
* `*.lab.wombacher.dev` is a CNAME to the node. Every name below `lab`
  reaches the shared gateway. Together with "first ListenerSet wins"
  from ADR-0026, any namespace can serve any such name. Accepted there.

Not verified: what the `domains` module sets for CAA on
`wombacher.dev` today. Only the variable `caa_ttl` was read.

Source: <https://letsencrypt.org/docs/caa/>

### L8 Items of the CIS guide that ADR-0022 does not name

Where: `ansible/node.yml:215-255` and ADR-0022.

ADR-0022 lists what it applies and what it skips. The current k3s
hardening guide has more items. Each needs one line in an ADR, as
applied or as skipped with a reason:

* `enable-admission-plugins=NodeRestriction,EventRateLimit`. The ADR
  skips EventRateLimit. NodeRestriction is not named. Not verified:
  that k3s turns it on by default.
* The sysctl file `90-kubelet.conf` with `vm.panic_on_oom=0`,
  `vm.overcommit_memory=1`, `kernel.panic=10` and
  `kernel.panic_on_oops=1`. The ADR covers it with
  `protect-kernel-defaults`.
* Control 5.1.5: `automountServiceAccountToken: false` on the default
  ServiceAccounts.
* Control 1.2.21: `request-timeout`.
* The guide puts PSA config and audit files under
  `/var/lib/rancher/k3s/server/`. This repo uses `/etc/rancher/k3s/`
  and `/var/log/k3s-audit/`. Both work.

Host items that are not part of the guide: `kernel.kptr_restrict` and
`kernel.yama.ptrace_scope` are at their weak defaults in Debian 13,
`kernel.dmesg_restrict` and `kernel.unprivileged_bpf_disabled` are
already set. No source confirms that the first two are safe for a
Kubernetes node, so they are not recommended here.

Source: <https://docs.k3s.io/security/hardening-guide>

### L9 Secret handling details

* `.params2env.yaml:11-19` lists the SSH private key and the age
  private key with `format: github-env`. The README says the file is
  for manual use. A run of `params2env read` without arguments in a
  workflow would write both into the job environment, which ADR-0015
  wants to avoid. Remove the two private entries, or the file.
* `.gitignore:1293-1294` ignores `secret*` and `.secret*` in every
  folder. A file `secret.sops.yaml` or `secrets.sops.yaml` in a cluster
  folder is ignored by Git without a message. Flux then never sees it.
  The README example `my-secret.sops.yaml` is not affected. Add
  `!*.sops.yaml` after the two lines.
* `Taskfile.yml:53` and `58` put `{{.CLUSTER}}` and `{{.SSH_USER}}`
  into a shell line without quotes. Both come from the person who runs
  the task. Quote them.
* The age key of a cluster is a Secret in `flux-system`. Every
  cluster-admin can read it, so every app repo in the state of H3.
* The recovery key decrypts the secrets of all clusters. It is kept
  outside AWS, as ADR-0010 states. Where and how is not written down.
  One line in the README helps the next rebuild.
* README "Create an age key" writes the private key to `/dev/shm` with
  `umask 077` and removes it with `shred`. That is fine.

### L10 Docs and cleanup

* `README.md:434-442`: the text says to switch the issuer to
  production, the snippet shows `letsencrypt-staging`.
* `README.md:525-527` lists Codeberg and GitLab as mirrors. The mirror
  workflow also pushes to SourceHut by default
  (`build-helper-scripts/.github/workflows/mirror.yml:18-21`).
* `README.md:168-184`, step 8: see M9, the commit does not start the
  pipeline.
* `clusters/lab-wombacher-dev/infrastructure.yaml:40`: the comment
  ends with "as before". It refers to a state before ADR-0028.
* `.golangci.yml` and the `helmlint` hook
  (`.pre-commit-config.yaml:71-74`) come from a template. The repo has
  no Go code and no chart.
* `.cz.toml` has `version = "0.0.0"` and no tag exists. Fine if no
  release is planned.
* ADR-0004, Consequences: see M4.
* ADR-0008: see M8 for the checksum sentence.
* ADR-0022: see M7, the firewall is not named.

### L11 Backups and restore

Where: `README.md:131-133`, Hetzner Backups are turned on by hand.

* The backups hold the k3s datastore with all Secrets in plain text,
  the `sops-age` Secret, the token signing key and the cluster CA
  keys. Access to the Hetzner project is access to all of them. That
  follows from the skipped secrets encryption in ADR-0022.
* The documented way back is a rebuild plus Git. That covers
  everything in Git. Data of apps is not covered and has no owner yet.
  Decide per app, together with H3.
* A restore from a Hetzner backup was not described as tested.

## Accepted risks from ADRs

These were checked and are not challenged.

| ADR | Risk | Note |
| --- | --- | --- |
| 0004 | Every admin key is root through passwordless sudo | The value of H1 and M4 follows from it. |
| 0007, 0014 | Nightly updates and reboots without a person | M10 adds the missing report. |
| 0010 | The recovery key decrypts all clusters | See L9. |
| 0011 | Flux cannot decrypt until `task secret` ran | None. |
| 0013 | k3s follows the stable channel at once | A bad k3s release reaches all clusters in one night. |
| 0017 | The ACME account mail address is public | None. |
| 0020 | Pods get no AWS credentials after a rebuild until the JWKS is published | See M9 for the publish path. |
| 0022 | API port 6443 open to the internet | A client certificate cannot be revoked without a CA replacement. The firewall cannot limit the source without a fixed address. |
| 0022 | No secrets encryption at rest | k3s stores the encryption key on the same disk, so the reason holds. See L11. |
| 0022 | Egress open | See L4 for one exception. |
| 0023 | `istio-system` runs at Pod Security `privileged` | Required by the CNI agent and ztunnel. |
| 0025 | A namespace created while Kyverno is down has no policy until it changes | Not verified: the failure policy of the Kyverno webhook, see open check C13. |
| 0026 | Any namespace can claim any host name first | Under H3 option 2 this is the same trust level anyway. |

## Findings in other reviews that name this repo

| Finding | Topic | Here |
| --- | --- | --- |
| Repo H2 | One shared deploy key on account level for all mirrors | no change here, this repo reads that key in the mirror job |
| Repo H3 | No branch rules and no security settings for the GitHub repos | H2 step 1, M9 step 3 |
| Repo M3 | Repo role trust does not bind the workflow | H1 step 5 |
| Repo M6 | Movable refs in the mirror workflow | H1 steps 2 and 3 |
| Repo L1 | `kms:Decrypt` of the deploy key feature has no condition, names `k8s-mgmt` | M3 step 5 |
| Repo L7 | `github-env` format of `params2env` with values that have line breaks | L9, the mirror workflow loads the deploy key that way |

Notes:

* Repo M3 notes two trusted `sub` formats per role
  (`git-repo-mgmt/modules/repos/locals.tf:49-53`). The GitHub docs
  confirm the format with IDs for repos created after 2026-07-15. Which
  one this repo uses is open check C2. The other one can then be
  removed from the trust policy.
* `domain-mgmt` has no review file. M9 lists what this review saw
  there. It is not a full review of that repo.

## Checked without finding

* The pipeline pins the host keys (`ansible.yml:49-52`,
  `ansible/files/known_hosts`). Ansible host key checking is on by
  default and `ansible.cfg` does not change it.
* The SSH key goes from the AWS CLI through a pipe into `ssh-agent`.
  The explicit `shell: bash` adds `pipefail`, so a failed read stops
  the step.
* The Ansible workflow has no `pull_request` trigger. Code from a fork
  does not run with the role. A manual run on another branch gets
  another `sub`.
* The workflow permissions are `id-token: write` and `contents: read`.
  The pre-commit workflow has `contents: read` only.
* The sudoers file and the sshd file are validated before they are
  written. The apt config files too.
* `password: '*'` blocks password login and keeps key login, also with
  `UsePAM yes`.
* `authorized_key` with `exclusive: true` runs per account, so the
  note about loops in its docs does not apply.
* `-e ansible_user=...` wins over the play variable in `bootstrap.yml`,
  as the README states.
* The kubeconfig tasks set `no_log`, `diff: false` and mode `0600`.
* Pod Security `restricted` is the default for enforce, audit and warn,
  with the `v1` config API. Only `kube-system` is exempt. The
  namespaces `istio-system` and `system-upgrade` set `privileged`
  themselves, all others have no label.
* `service-account-extend-token-expiration=false`, the PID limit, the
  idle timeout and the cipher list match the k3s hardening guide.
* system-upgrade-controller v0.21.1 has no cluster-admin binding. Its
  ClusterRole is limited to nodes, jobs, CRDs, leases and Plans. Its
  container runs as non-root with all capabilities dropped. The upgrade
  Jobs are privileged, which an upgrade of k3s needs.
* The patches for pod-identity-webhook give it a non-root user, a
  read-only root file system, no capabilities and the default seccomp
  profile.
* The Kyverno chart grants the background controller create, update,
  patch and delete on NetworkPolicies by default. No extra RBAC is
  needed. The chart excludes `kube-system` and its own namespace from
  its webhooks, both have a static policy in this repo.
* The generated NetworkPolicy allows TCP 15008 from the ingress
  namespace, as the Istio page for ambient and NetworkPolicy asks.
* The gateway pod binds 80 and 443 with the sysctl
  `net.ipv4.ip_unprivileged_port_start`, which Pod Security
  `restricted` allows. The policy `allow-web` uses the right ports.
* The ValidatingAdmissionPolicy has `failurePolicy: Fail` and the
  binding uses `Deny`. It needs no webhook.
* A semver range without pre-release part skips pre-releases.
* The `sops-age` Secret uses the entry `age.agekey`. Flux needs the
  suffix `.agekey`.
* `.sops.yaml` encrypts `data` and `stringData` only and has no rule
  for files outside a cluster folder.
* The Ansible collection is pinned to an exact version.
* k3s renews its certificates at a restart when they expire within 120
  days. The nightly upgrades restart k3s often enough.
* No secret in the repo. The gitleaks hook passes. No `*.sops.yaml`
  file exists yet.

## Open checks

No check was run in a live system. Each check below has all it needs to
be run later without other notes.

### Before you start

Tools, on the workstation:

| Tool | Needed for | Note |
| --- | --- | --- |
| `gh`, logged in as `wombelix` | C1, C2, C14 | syntax from <https://cli.github.com/manual/gh_api>, not run |
| `aws` with an SSO admin session in `992382418145` | C5, C6 | syntax from <https://docs.aws.amazon.com/cli/latest/reference/>, not run |
| `hcloud` with a token of the project | C3 | syntax from <https://github.com/hetznercloud/cli>, not run |
| `kubectl` with `~/.kube/lab.wombacher.dev.yaml` | C7 to C13, C15 | `kubectl` v1.37.4 was at hand, the flags were checked with `--help` |
| `cosign` | C11 | syntax from <https://docs.sigstore.dev/cosign/verifying/verify/>, not run |
| `nc`, `nmap`, `jq` | C3, C5 | none |
| SSH as `wombelix` to the node | C4, C9 | none |

If a command fails on its syntax, check it with `--help`.

Order with the fewest changes of context:

1. Workstation, no cluster: C1, C14, C2, C3, C5, C6, C11.
2. Node: C4.
3. Cluster, read only: C8, C13, C15.
4. Cluster, with test objects: C7, C9, C10, C12.

All test objects use namespaces that start with `review-`. One command
removes what a broken run left behind:

```bash
kubectl get namespace -o name | grep '^namespace/review-' | xargs -r kubectl delete
```

For the cluster checks:

```bash
export KUBECONFIG=~/.kube/lab.wombacher.dev.yaml
```

### Overview

Write the date into the last column when a check is done.

| Check | For | Runs on | Changes state | Done |
| --- | --- | --- | --- | --- |
| C1 | H2 | workstation | no | |
| C2 | H1, H2 | GitHub, side branch | temporary branch | |
| C3 | M7, M1, M6 | workstation, outside host | no | |
| C4 | L1, M4, M7 | node | no | |
| C5 | M3 | workstation | no | |
| C6 | M3, M4 | workstation | no | |
| C7 | M1 | cluster | temporary namespace | |
| C8 | M1 | cluster | no | |
| C9 | M2 | cluster and node | no | |
| C10 | L4 | cluster | temporary namespace | |
| C11 | M5 | workstation | no | |
| C12 | M6 | cluster | two temporary namespaces | |
| C13 | ADR-0025 | cluster | no | |
| C14 | H2 | workstation | no | partly, 2026-12-19 |
| C15 | M5, M10 | cluster | no | |

### C1 Rules on main

For: H2 step 1. The result says if `main` has any protection today.

Run on: workstation, `gh`.

```bash
gh api repos/wombelix/k8s-mgmt/rulesets
gh api repos/wombelix/k8s-mgmt/branches/main/protection
gh api repos/wombelix/k8s-mgmt/environments --jq '.environments[].name'
gh api repos/wombelix/k8s-mgmt --jq '{allow_auto_merge, delete_branch_on_merge}'
```

Expected today: `[]` for the rulesets, an error "Branch not protected"
(HTTP 404) for the protection, no environment.

Expected after the fix: one ruleset that targets `main`. The second
command still returns 404, rulesets are not listed there. After H2
step 4 the third command shows the environment.

If the result differs: if a ruleset exists, read its rules with
`gh api repos/wombelix/k8s-mgmt/rulesets/<id>` and compare them with H2
step 1. `allow_auto_merge: true` together with no required check
confirms the warning of the Renovate docs in H2.

Repeat the first two commands for `build-helper-scripts`, `params2env`
and `domain-mgmt`.

Result:

### C2 OIDC claims

For: H1 step 5 and H2 step 4. The result gives the exact strings for
the trust policy: the `sub` format of this repo and the value of
`job_workflow_ref`.

Run on: GitHub, with a temporary workflow on a side branch. A push to a
side branch does not start the Ansible workflow or the mirror workflow,
both run on `main` only. The side branch cannot assume the role, its
`sub` has another ref.

First the `sub` template. Expected: 404 or `use_default: true`.

```bash
gh api repos/wombelix/k8s-mgmt/actions/oidc/customization/sub
```

Then create the branch `review-oidc` with this file as
`.github/workflows/review-oidc.yml`, and push the branch. The step
prints claims only, never the token. The claims are not secret, the
log of a public repo is public.

```yaml
name: Review OIDC claims

on:
  push:
    branches: [review-oidc]

permissions:
  id-token: write
  contents: read

jobs:
  claims:
    runs-on: ubuntu-latest
    steps:
      - name: Print claims
        shell: bash
        run: |
          RESPONSE="$(curl -sS -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com")"
          PAYLOAD="$(echo "$RESPONSE" | jq -r .value | cut -d. -f2 | tr '_-' '/+')"
          # base64 wants padding, the token has none
          while [ $(( ${#PAYLOAD} % 4 )) -ne 0 ]
          do
            PAYLOAD="${PAYLOAD}="
          done
          echo "$PAYLOAD" | base64 -d | jq '{sub, aud, ref, repository, repository_id, repository_owner_id, workflow_ref, job_workflow_ref}'
```

```bash
git switch -c review-oidc
git add .github/workflows/review-oidc.yml
git commit -s -m "ci: print OIDC claims for the review"
git push origin review-oidc
gh run list --workflow review-oidc.yml --limit 1
gh run view --log <run id> | grep -A 10 '"sub"'
```

Expected: `sub` in one of these two forms, with `review-oidc` as
branch. The repo was created after 2026-07-15 if the second form shows.

```text
repo:wombelix/k8s-mgmt:ref:refs/heads/review-oidc
repo:wombelix@16312366/k8s-mgmt@<repo id>:ref:refs/heads/review-oidc
```

Expected for `job_workflow_ref`: unknown for a job that is not a
reusable workflow. If it holds
`wombelix/k8s-mgmt/.github/workflows/review-oidc.yml@refs/heads/review-oidc`,
the condition of H1 step 5 works for the Ansible role with
`ansible.yml@refs/heads/main`. If it is empty, use the claim that holds
the workflow file in the output. Check first that IAM offers it as
condition key, the list in H1 names `job_workflow_ref` and `workflow`.

For the mirror job the docs give
`wombelix/build-helper-scripts/.github/workflows/mirror.yml@refs/heads/main`.
To confirm, add the same step to the reusable workflow in a side branch
of `build-helper-scripts` and call it from `review-oidc.yml` with
`uses: wombelix/build-helper-scripts/.github/workflows/mirror.yml@<branch>`.
After H1 step 2 the value ends with the pinned SHA or the ref the
caller wrote. Read it the same way before the trust policy is changed.

If the result differs: remove the unused `sub` format from
`git-repo-mgmt/modules/repos/locals.tf:49-53`, see the note under
[Findings in other reviews](#findings-in-other-reviews-that-name-this-repo).

Cleanup:

```bash
git switch main
git branch -D review-oidc
git push origin --delete review-oidc
```

Result:

### C3 Firewall

For: M7 step 1. M1 and M6 name the firewall as the only control from
outside, so their rating depends on this result.

Run on: workstation with `hcloud`, then a machine outside the Hetzner
project for the port tests.

```bash
hcloud firewall list
hcloud firewall describe <name>
hcloud firewall describe <name> -o json | jq '{rules, applied_to}'
```

Expected: one firewall. `applied_to` names the server or a label
selector that matches it. Inbound rules for TCP 22, 80, 443 and 6443
and for ICMP, each with the sources `0.0.0.0/0` and `::/0`. No outbound
rule.

Write the rules into M7. Note if the firewall is applied by label or by
server. Applied by server means a new VM starts without a filter.

From outside, IPv4 and IPv6:

```bash
for port in 22 80 443 6443
do
  nc -4 -vz -w 3 lab.wombacher.dev "$port"
  nc -6 -vz -w 3 lab.wombacher.dev "$port"
done
for port in 10250 30000 32767 15021
do
  nc -4 -vz -w 3 lab.wombacher.dev "$port"
  nc -6 -vz -w 3 lab.wombacher.dev "$port"
done
sudo nmap -sU -p 8472 lab.wombacher.dev
sudo nmap -6 -sU -p 8472 lab.wombacher.dev
```

Expected: the first loop connects on all four ports for both families.
The second loop times out on all. `nmap` reports `open|filtered` for
UDP 8472. That is the normal answer for a dropped UDP packet, a `closed`
would mean the packet reached the node.

If the result differs: an open port in the second loop, or `closed` for
8472, means the firewall does not cover it. M7 then rises to High. An
IPv6 port that is open while the IPv4 port is closed means the `::/0`
side of the rules is wrong.

Result:

### C4 Node state

For: L1, M4, M7. Run on: the node, as `wombelix`.

```bash
ssh wombelix@lab.wombacher.dev
```

Listening sockets. Expected: `22`, `6443`, `10250` and the k3s internal
ports on `127.0.0.1`. Note every socket that listens on `*` or `[::]`.
A line with UDP `8472` answers the open point of M7.

```bash
sudo ss -lntup
```

sshd. Expected: only `10-hardening.conf`, or also a
`50-cloud-init.conf`. Expected values: `passwordauthentication no`,
`permitrootlogin no`, `kbdinteractiveauthentication no`,
`x11forwarding yes`, `maxauthtries 6`, no `allowusers` line.

```bash
ls -l /etc/ssh/sshd_config.d/
sudo sshd -T | grep -Ei 'passwordauth|permitroot|kbdinteractive|x11forwarding|allowusers|maxauthtries'
```

Accounts and keys. Expected: the accounts `wombelix` and `k8s-mgmt`,
one sudoers file for each, one key line per account, one key line for
root.

```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 65000 {print $1}'
sudo ls -l /etc/sudoers.d/
sudo wc -l /root/.ssh/authorized_keys /home/*/.ssh/authorized_keys
```

Leftovers of the install, for M8. Expected: both scripts and `helm`
exist. Note the helm version.

```bash
ls -l /usr/local/bin/
/usr/local/bin/helm version --short
```

Sysctl defaults, for L8. Expected: `1`, `2`, `0`, `0`.

```bash
sysctl kernel.dmesg_restrict kernel.unprivileged_bpf_disabled \
  kernel.kptr_restrict kernel.yama.ptrace_scope
```

If the result differs: an account or a sudoers file that is not in
`admin_users` confirms M4 on the live node. `passwordauthentication
yes` means another file wins over `10-hardening.conf`, then L1 rises to
High.

Result:

### C5 The pipeline role reads an age key

For: M3. It proves the finding today and tests the fix later.

Run on: workstation, `aws` with the SSO admin session. The command
prints the name of the parameter only, never its value.

```bash
CREDS="$(aws sts assume-role \
  --role-arn arn:aws:iam::992382418145:role/GitHubOIDC-k8s-mgmt-ResourceAccess \
  --role-session-name review-m3 \
  --query Credentials --output json)"
export AWS_ACCESS_KEY_ID="$(echo "$CREDS" | jq -r .AccessKeyId)"
export AWS_SECRET_ACCESS_KEY="$(echo "$CREDS" | jq -r .SecretAccessKey)"
export AWS_SESSION_TOKEN="$(echo "$CREDS" | jq -r .SessionToken)"
aws sts get-caller-identity --query Arn
aws ssm get-parameter --region eu-central-1 --with-decryption \
  --name /projects/k8s-mgmt/lab.wombacher.dev/age-private-key \
  --query Parameter.Name
aws ssm get-parameter --region eu-central-1 --with-decryption \
  --name /projects/k8s-mgmt/ssh-private-key-openssh \
  --query Parameter.Name
```

Expected today: the ARN ends with
`assumed-role/GitHubOIDC-k8s-mgmt-ResourceAccess/review-m3`. Both reads
return the name.

Expected after the fix: the same two reads still work for the old
paths until M3 step 3 deletes them. A read of the new path of the age
key, for example `/clusters/lab.wombacher.dev/age-private-key`, ends
with `AccessDeniedException`.

If the result differs: access denied today on the age key means the
role has no `kms:Decrypt` for it. M3 then drops to Low, the path is
still wrong.

Cleanup:

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN CREDS
```

Result:

### C6 Parameters of the repo

For: M3 and M4. Run on: workstation, `aws` with the SSO admin session.
The command prints no values.

```bash
for region in eu-central-1 eu-west-1
do
  aws ssm get-parameters-by-path --region "$region" --recursive \
    --path /projects/k8s-mgmt/ \
    --query 'Parameters[].[Name,Type,Version,LastModifiedDate]' \
    --output table
done
```

Expected: the SSH key parameters that `git-repo-mgmt` creates, and
`age-private-key` (SecureString) and `age-public-key` (String) per
cluster. The same list in both regions.

Note the date of the SSH private key. It is the age of the pipeline
key, for M4. Note every parameter that is not expected. The repo
review asks to search for readers of `ssh-private-key-pem` and
`ssh-key-fingerprint-md5`.

Result:

### C7 Test of the Gateway policy

For: M1. Run on: cluster. It creates one empty namespace and nothing
else, both objects are sent as dry run.

Save as `review-m1.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: review-label
  namespace: review-m1
  labels:
    acme.cert-manager.io/http01-solver: "true"
spec:
  parentRefs:
    - name: ingress
      namespace: istio-ingress
  hostnames:
    - review-m1.lab.wombacher.dev
  rules:
    - backendRefs:
        - name: none
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: review-plain
  namespace: review-m1
spec:
  parentRefs:
    - name: ingress
      namespace: istio-ingress
  rules:
    - backendRefs:
        - name: none
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: review-grpc
  namespace: review-m1
spec:
  parentRefs:
    - name: ingress
      namespace: istio-ingress
  rules:
    - backendRefs:
        - name: none
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: ListenerSet
metadata:
  name: review-port
  namespace: review-m1
spec:
  parentRef:
    name: ingress
    namespace: istio-ingress
  listeners:
    - name: any-host-any-port
      port: 8443
      protocol: HTTPS
      tls:
        certificateRefs:
          - name: none
```

```bash
kubectl create namespace review-m1
kubectl apply --dry-run=server -f review-m1.yaml
kubectl delete namespace review-m1
```

Expected today:

| Object | Result |
| --- | --- |
| `review-label` | created (server dry run) |
| `review-plain` | refused with "Only cert-manager challenge routes may attach" |
| `review-grpc` | created (server dry run) |
| `review-port` | created (server dry run) |

Expected after the fix: `review-label` and `review-port` are refused by
the policy. `review-grpc` is still created, the policy does not match
it. The listener then rejects it. To see that, apply it without dry run
and read its status. Expected: the condition `Accepted` is `False` with
the reason `NotAllowedByListeners`.

```bash
kubectl create namespace review-m1
kubectl apply -f review-m1.yaml
kubectl -n review-m1 get grpcroute review-grpc \
  -o jsonpath='{.status.parents[*].conditions}' | jq .
kubectl delete namespace review-m1
```

If the result differs: `review-plain` created today means the policy or
its binding is not active. Check with
`kubectl get validatingadmissionpolicy,validatingadmissionpolicybinding`.
An error about an unknown kind for GRPCRoute or ListenerSet means the
CRD is not installed, then that way is closed on this cluster.

Result:

### C8 Name of the cert-manager ServiceAccount

For: M1 step 2. Run on: cluster.

```bash
kubectl -n cert-manager get deployment cert-manager \
  -o jsonpath='{.spec.template.spec.serviceAccountName}'
```

Expected: `cert-manager`. The user name for the policy is then
`system:serviceaccount:cert-manager:cert-manager`.

If the result differs: use the name that is printed in the expression
of M1 step 2.

Result:

### C9 Exec and Secret reads in the audit log

For: M2. Run on: cluster for the two calls, node for the log.

```bash
date -u +%Y-%m-%dT%H:%M
kubectl -n kube-system exec deploy/coredns -- /coredns -version
kubectl -n flux-system get secret sops-age -o name
```

On the node, with the minute that `date` printed:

```bash
sudo grep '<minute>' /var/log/k3s-audit/audit.log \
  | grep -c '"subresource":"exec"'
sudo grep '<minute>' /var/log/k3s-audit/audit.log \
  | grep '"resource":"secrets"' | grep -c '"name":"sops-age"'
sudo du -sh /var/log/k3s-audit/
```

Expected today: `0` and `0`.

Expected after the fix: at least `1` for each. The exec line has
`"verb":"get"`. Compare the size of the folder one week after the fix
with the value of today.

If the result differs: a count above `0` today for exec means the
client used SPDY and the verb `create`. Check with
`kubectl version --client`. The finding stays, clients newer than 1.31
use WebSockets.

Result:

### C10 Metadata service from a pod

For: L4. Run on: cluster. It creates one namespace with one pod. The
image tag `latest` is fine for a test that is deleted at once.

Save as `review-l4.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: review-l4
---
apiVersion: v1
kind: Pod
metadata:
  name: curl
  namespace: review-l4
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 100
    runAsGroup: 101
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: curl
      image: docker.io/curlimages/curl:latest
      command: ["sleep", "3600"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
```

```bash
kubectl apply -f review-l4.yaml
kubectl -n review-l4 wait --for=condition=Ready pod/curl --timeout=120s
kubectl -n review-l4 exec curl -- curl -s -m 3 -o /dev/null \
  -w '%{http_code}\n' http://169.254.169.254/hetzner/v1/metadata
kubectl -n review-l4 exec curl -- curl -s -m 3 \
  http://169.254.169.254/hetzner/v1/metadata/hostname
kubectl -n review-l4 exec curl -- curl -s -m 3 -o /dev/null \
  -w '%{http_code}\n' http://169.254.169.254/hetzner/v1/userdata
kubectl delete -f review-l4.yaml
```

The last path comes from the cloud-init data source, the Hetzner docs
do not list it. The command prints the status code only, in case user
data holds a secret.

Expected today: unknown. `200` and the host name mean every pod reaches
the service. `200` on the last call means user data is served to pods.

Expected after the fix of L4: `000` for all three, the calls time out.

If the result differs: `000` today means pods do not reach the service,
then L4 has no metadata point and the egress policy is not needed for
it. `200` on user data: read it once on the node with the same URL and
check that it holds no secret.

Result:

### C11 Chart signatures

For: M5 step 2. Run on: workstation, `cosign`. Take the tags from C15.

```bash
COSIGN_REPOSITORY=ghcr.io/kyverno/signatures cosign verify \
  ghcr.io/kyverno/charts/kyverno:<tag> \
  --certificate-identity-regexp='https://github.com/kyverno/kyverno/.github/workflows/helm-release.yaml@refs/tags/*' \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com
cosign verify ghcr.io/kyverno/charts/kyverno:<tag> \
  --certificate-identity-regexp='https://github.com/kyverno/kyverno/.github/workflows/helm-release.yaml@refs/tags/*' \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com
cosign tree ghcr.io/controlplaneio-fluxcd/charts/flux-operator:<tag>
cosign tree quay.io/jetstack/charts/cert-manager:<tag>
cosign tree ghcr.io/istio/release/charts/istiod:<tag>
```

Expected: the first command verifies. The second one shows if the
signature is also next to the chart. Flux reads it there. The three
`tree` commands list signatures if there are any.

How to read the result:

| Result | Step for M5 |
| --- | --- |
| second Kyverno command verifies | add `spec.verify` as in the draft of M5 |
| only the first verifies | Flux cannot use it, note it in M5 and leave Kyverno without `verify` |
| Flux Operator has a signature | read the identity with `cosign verify` and the issuer `https://token.actions.githubusercontent.com`, then add `spec.verify` |
| cert-manager has a signature | it is made with a key, add `verify.secretRef` with the public key from <https://cert-manager.io/docs/installation/code-signing/> |
| Istio has none | no step, note it in M5 |

Test every `spec.verify` on the cluster before the merge. A wrong
identity stops the upgrades of that chart. The OCIRepository then shows
`READY False` with a verification error.

Result:

### C12 NodePort and NetworkPolicy

For: M6. It answers if the generated NetworkPolicy also blocks traffic
that enters through a NodePort. Run on: cluster. It creates two
namespaces.

Save as `review-m6.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: review-m6-server
---
apiVersion: v1
kind: Namespace
metadata:
  name: review-m6-client
---
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: review-m6-server
  labels:
    app: web
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 101
    runAsGroup: 101
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: web
      image: docker.io/nginxinc/nginx-unprivileged:latest
      ports:
        - containerPort: 8080
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: review-m6-server
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30080
---
apiVersion: v1
kind: Pod
metadata:
  name: curl
  namespace: review-m6-client
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 100
    runAsGroup: 101
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: curl
      image: docker.io/curlimages/curl:latest
      command: ["sleep", "3600"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
```

```bash
kubectl apply -f review-m6.yaml
kubectl -n review-m6-server wait --for=condition=Ready pod/web --timeout=120s
kubectl -n review-m6-client wait --for=condition=Ready pod/curl --timeout=120s
kubectl -n review-m6-server get networkpolicy
POD_IP="$(kubectl -n review-m6-server get pod web -o jsonpath='{.status.podIP}')"
NODE_IP="$(kubectl get node -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')"
echo "pod $POD_IP node $NODE_IP"
kubectl -n review-m6-client exec curl -- curl -s -m 3 -o /dev/null \
  -w 'pod address: %{http_code}\n' "http://$POD_IP:8080"
kubectl -n review-m6-client exec curl -- curl -s -m 3 -o /dev/null \
  -w 'cluster address: %{http_code}\n' "http://web.review-m6-server:8080"
kubectl -n review-m6-client exec curl -- curl -s -m 3 -o /dev/null \
  -w 'node port: %{http_code}\n' "http://$NODE_IP:30080"
```

From a machine outside, while the objects exist:

```bash
curl -s -m 3 -o /dev/null -w 'outside: %{http_code}\n' http://lab.wombacher.dev:30080
```

```bash
kubectl delete -f review-m6.yaml
```

Expected: the `get networkpolicy` line shows `namespace-ingress`,
created by Kyverno. `pod address` and `cluster address` print `000`,
the policy blocks another namespace. `outside` prints `000`, the
firewall of M7 blocks the port. `node port` is unknown.

How to read the result:

| `node port` | `outside` | Meaning |
| --- | --- | --- |
| `200` | `000` | The policy does not cover NodePorts. The firewall is the only control. M6 stays Medium. |
| `000` | `000` | The policy also covers NodePorts. M6 drops to Low, the admission policy is still useful for LoadBalancer and `externalIPs`. |
| any | `200` | The port is open to the internet. M6 and M7 rise to High. |

If `pod address` prints `200`, the generated policy does not work at
all. Check the Kyverno pods and the GeneratingPolicy first.

After the fix of M6: `kubectl apply -f review-m6.yaml` refuses the
Service with "Only the ingress gateway may use NodePort or
LoadBalancer".

Result:

### C13 Webhook failure policies

For: the row of ADR-0025 in
[Accepted risks from ADRs](#accepted-risks-from-adrs). Run on: cluster.

```bash
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations \
  -o custom-columns='NAME:.metadata.name,POLICY:.webhooks[*].failurePolicy'
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations \
  -o json | jq -r '.items[] | .metadata.name as $n | .webhooks[]
    | select(any(.rules[]?.resources[]?; . == "namespaces" or . == "*"))
    | "\($n) \(.name) \(.failurePolicy)"'
```

Expected: the second command lists the webhooks that see a Namespace.
ADR-0025 states that the webhook of the GeneratingPolicy never blocks,
so its line shows `Ignore`. `pod-identity-webhook` shows `Ignore` in
the first list.

If the result differs: a Kyverno webhook for namespaces with `Fail`
means no namespace can be created while Kyverno is down. That is a new
Low finding and a wrong sentence in ADR-0025.

Result:

### C14 Renovate commits

For: H2. It answers who merges Renovate pull requests and if the
commits are signed.

Partly done on 2026-12-19, from the local clone at `c40c212`:

* All 24 commits of `renovate[bot]` on `main` have the committer
  `GitHub <noreply@github.com>` and a PGP signature. They were created
  by GitHub, as squash merge.
* 126 of 128 commits of the owner have no signature. The two signed
  ones have GitHub as committer.

Meaning for H2: a ruleset with "signed commits" (H2 step 1) refuses a
push of the owner until commit signing is set up on the workstation.
Commit verification in Flux (H2 step 5) would have to trust the PGP key
GitHub uses for web commits, or every Renovate merge stops the sync.

The commands for the local part:

```bash
git log --format='%h|%an|%cn' | head -20
git cat-file -p <commit> | grep -c '^gpgsig'
```

Still open, with `gh`: who merged, Renovate or the auto-merge of
GitHub.

```bash
gh pr list --repo wombelix/k8s-mgmt --state merged --limit 5 \
  --json number,title,mergedBy,mergedAt
gh api repos/wombelix/k8s-mgmt/commits/7de9203 \
  --jq '.commit.verification | {verified, reason}'
```

Expected: `mergedBy` is `renovate[bot]` if Renovate merged itself. It
is the owner or empty if GitHub auto-merge did it. `verified: true`
with the reason `valid`.

If `mergedBy` shows GitHub auto-merge and C1 shows no required check,
the warning of the Renovate docs applies in full: a pull request can
merge before its check ended.

Result:

### C15 Flux state and versions

For: M5 and M10, and for the tags in C11. Run on: cluster.

```bash
kubectl -n flux-system get fluxinstance,kustomization
kubectl get helmrelease -A
kubectl get ocirepository -A \
  -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,REVISION:.status.artifact.revision'
kubectl get node -o custom-columns='NAME:.metadata.name,K3S:.status.nodeInfo.kubeletVersion'
kubectl -n flux-system get events --field-selector type=Warning --sort-by=.lastTimestamp | tail -20
```

Expected: all objects show `READY True`. Note the chart versions and
the k3s version. The last command shows the failures that M10 wants
reported.

For M5: note if the Istio charts all show the same version. Different
versions at the same time confirm that the four charts upgrade on
their own.

If the result differs: an object with `READY False` is a failure that
nobody was told about, which is M10 on the live cluster.

Result:

## Suggested order of work

1. Run the open checks C1 to C6, C8 and C13 to C15. Note the results in
   this file.
2. H2 step 1, rules on `main`, for this repo, `build-helper-scripts`,
   `params2env` and `domain-mgmt`.
3. H1, pin all refs. Then H2 step 3, the Renovate rules.
4. M3, move the age keys and rotate once.
5. H1 step 5, split the role. Then H2 step 4, the environment.
6. M2 and M4. Both are changes to the playbooks only.
7. M7, write down the firewall and add it to the runbook.
8. Decide H3. Before the first app.
9. M1 and M6, with the tests C7 and C12.
10. M9 in `domain-mgmt`.
11. M5, with a new ADR per changed decision. Step 3 first if H3
    option 1 was taken.
12. M8 and M10.
13. Low findings, in any order.

## How the facts were verified

* All files of this repo at `7de9203` were read, all ADRs included.
* Both infrastructure groups were rendered with
  `kubectl kustomize infrastructure/controllers` and
  `kubectl kustomize infrastructure/configs`. Statements about the
  upstream manifests of system-upgrade-controller v0.21.1 and
  pod-identity-webhook v0.6.20 come from that output.
* GitHub, Renovate, AWS, Flux, Flux Operator, k3s, Kubernetes, Gateway
  API, Istio, cert-manager, Kyverno, Let's Encrypt, Ansible, Debian,
  OpenSSH, helm and Hetzner statements come from the official docs or
  the source code, read on 2026-12-18 and 2026-12-19. The links are in
  each finding.
* Versions seen in the docs at that time: k3s stable v1.37.4+k3s1,
  Istio 1.32.2, Kyverno v1.20.0 with chart 3.10.0, Gateway API v1.7.0
  in k3s, `actions/checkout` v7.0.1,
  `aws-actions/configure-aws-credentials` v6.3.3,
  `go-task/setup-task` v2.2.0, OpenSSH 10.0p1 and unattended-upgrades
  2.12 in Debian 13.
* Debian defaults come from the package sources on
  <https://sources.debian.org>.
* Three statements are derived from several sources and not stated by
  one: the scope of FluxInstance patches, the audit result for exec in
  M2, and the name of the cert-manager ServiceAccount in M1. Each is
  marked in its finding.
* Not checked: the live cluster, the node, AWS, Hetzner, Cloudflare and
  the GitHub settings.

## Check commands

The repo defines its checks in `.pre-commit-config.yaml`: whitespace
and YAML hooks, markdownlint, REUSE, gitleaks, helmlint, ansible-lint,
actionlint and the Renovate config validator. The commit message hook
is commitizen. Two hooks need Docker.

```bash
pre-commit run --all-files
```

At the reviewed commit all hooks passed.

For a change to the manifests, render both groups. Expected: no error.

```bash
kubectl kustomize infrastructure/controllers > /dev/null
kubectl kustomize infrastructure/configs > /dev/null
```

For a change to the playbooks, preview it. It needs your SSH key for
the `wombelix` account. Expected: only the tasks you changed show a
diff.

```bash
task site -- --limit lab.wombacher.dev --check --diff
```

For a change to an admission policy or a manifest with a CRD, test
against the cluster. It needs the kubeconfig. Expected: no error for a
valid object, the policy message for a refused one.

```bash
kubectl apply --dry-run=server -f <file>
```

After a push, check Flux. Expected: all objects show `READY True`.

```bash
kubectl -n flux-system get fluxinstance,kustomization
kubectl get helmrelease -A
```

A push to `main` applies at once: the playbooks through the pipeline,
the manifests through Flux. Preview before the push.

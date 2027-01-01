<!--
SPDX-FileCopyrightText: 2027 Dominik Wombacher <dominik@wombacher.cc>

SPDX-License-Identifier: CC0-1.0
-->

# ADR-0029: Review for updates that run the site playbook

## Status

Accepted

Date: 2027-01-01

## Context

[ADR-0019](0019-dependency-updates-with-renovate.md) lets Renovate merge
minor, patch and digest updates automatically once the pre-commit check
passes.

[ADR-0015](0015-site-playbook-in-github-actions.md) runs the site
playbook in GitHub Actions. Some dependency updates start that run when
they merge, for example a new version of an action in that workflow or
of an Ansible collection.

The playbook changes the nodes. The pre-commit check does not test what
an update does to them.

## Decision

An update that runs the site playbook when it merges waits for review,
whatever its size. All other minor, patch and digest updates still merge
automatically.

## Consequences

- No dependency update changes the nodes without a review.
- These updates wait until someone merges them.
- An update that touches both the site playbook run and other parts
  waits as a whole.

## Alternatives Considered

- Automerge for every minor, patch and digest update needs no manual
  work. A bad update would reach the nodes without review.
- Review for every update is the safest option. It adds manual work for
  updates that do not touch the nodes.

## Related

- Amends: [ADR-0019](0019-dependency-updates-with-renovate.md)
- Depends on: [ADR-0015](0015-site-playbook-in-github-actions.md)

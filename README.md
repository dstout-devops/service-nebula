# Service Nebula

**A Kubernetes estate defined entirely as code, reproducible from an empty
machine.**

Terragrunt-managed infrastructure that stands up a KIND cluster and everything
on top of it — ingress, certificates, secrets, service mesh, registry proxy —
with no console steps and nothing configured by hand.

## The problem

A working cluster is rarely one tool. It is a cluster *plus* cert-manager plus
an ingress controller plus a secrets backend plus a CNI, each with its own
install path and its own ordering constraints. Reproducing someone else's
environment usually means following a wiki page and hoping.

Here the whole estate is one Terragrunt tree. Bootstrapping a new cluster is a
three-stage apply, and the ordering is expressed in the configuration rather
than in a runbook.

## Running it

```bash
./tg apply          # stand up the estate
./tg cluster-info   # what is running
./tg vault-ui       # port-forward the Vault UI
./tg traefik-ui     # port-forward the Traefik dashboard
./tg destroy        # tear it back down
```

`./apply.sh` performs the same three-stage bootstrap directly for a new
cluster.

## What is in the estate

| Component | Role |
|---|---|
| KIND | The cluster itself |
| Cilium | CNI and network policy |
| Traefik | Ingress |
| cert-manager | Certificate issuance |
| HashiCorp Vault | Secrets, with Kubernetes auth |
| Registry proxy | Pull-through image cache |

Written in HCL against Terraform, driven by Terragrunt, and runnable on
OpenTofu. Helm providers install the in-cluster components. A pull-request
self-audit workflow runs on every change.

## Scope

This is a lab estate, not a production platform. It runs on KIND, and the
certificates it issues are short-lived and local. It exists to make a complete,
opinionated cluster reproducible in one command — the value is the composition
and its ordering, not the individual components.

## Licence

See `LICENSE`.

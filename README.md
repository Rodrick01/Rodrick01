# Rodrigo Diez

Infrastructure, platform and networking, mostly on-premise. Córdoba, Argentina.

I run the platform of a group of companies with more than 20 sites: a FortiGate SD-WAN
with IPsec between sites, a Proxmox cluster, Nomad and Consul with a service mesh, CI/CD on
GitHub Actions and the observability around it. That work lives in private repositories.

## Labs

The repositories here are my own labs. Each README says what works today and what does not.

| Repo | What it is | State |
|---|---|---|
| [14-kubernetes-lab](https://github.com/Rodrick01/14-kubernetes-lab) | A Kubernetes cluster built by hand: kubeadm, containerd and Cilium | In progress |
| [06-ixp-bgp-peering](https://github.com/Rodrick01/06-ixp-bgp-peering) | An IXP lab for Containerlab: a GoBGP route server with FRR and GoBGP members | Works: CI deploys it and checks sessions, routes and a failover |
| [08-ipfix-telemetry-collector](https://github.com/Rodrick01/08-ipfix-telemetry-collector) | An IPFIX flow collector in Go: it decodes flows, applies the sampling rate and exposes Prometheus metrics | Works: CI runs it against softflowd, a real exporter |
| [01-nre-orchestrator](https://github.com/Rodrick01/01-nre-orchestrator) | A NetBox-driven reconciler that configures Nokia SR Linux over gNMI | Works: CI checks it end to end on four routers |
| [ai-consensus-gateway](https://github.com/Rodrick01/ai-consensus-gateway) | A gateway where one LLM drafts an answer and another reviews it | Works, with tests |

## How I work

I design, review and operate. Much of the code is written with AI agents under my
direction: I set the architecture and the acceptable risk, and every change goes through a
lab run, a pull request and a measured check.

# **Ian Douglas**

**Senior Platform Engineer | Cloud & Security Architect**

**[***Download Resume (PDF)***](files/Ian-Douglas-Resume.pdf)**

Platform and security engineer with 15+ years building secure, code-driven infrastructure on Kubernetes, AWS, Azure, GCP, and bare metal. Ships platforms as versioned releases through gated, Git-driven pipelines. Deep experience across the full lifecycle of identity and secrets infrastructure.

- [🛠️ Projects](#️-projects)
  - [☸️ Kubernetes / Infrastructure-as-Code](#️-kubernetes--infrastructure-as-code)
  - [🛡️ Security / Identity](#️-security--identity)
  - [📊 Data / AI Engineering](#-data--ai-engineering)
  - [🌲 Personal / Passion Projects](#-personal--passion-projects)
- [⚙️ Technical Proficiencies](#️-technical-proficiencies)
- [📁 Resume / Portfolio](#-resume--portfolio)

## 🛠️ Projects

> While the majority of my professional work is private, these repositories represent a selection of my public contributions and personal passion projects.

### ☸️ Kubernetes / Infrastructure-as-Code

- 🔷 **[Pearson Kubernetes Platform](files/bitesize/transforming-the-worlds-largest-education-company-with-kubernetes.md)** *Continuous delivery of platform-as-a-product: self-managed Kubernetes on AWS for 400 development teams, proven under 8.5M concurrent users at sub-250 ms. Fourteen independently versioned components, promoted through eight clusters to two production regions; releases went from 1–2 a year to several a day. ([PDF](files/bitesize/transforming-the-worlds-largest-education-company-with-kubernetes.pdf))*

- 🔷 **[Kate's Kitchen](https://github.com/iancaseydouglas/kates-kitchen)** *Kubernetes clusters a la carte: a radically simple Terraform UI for orchestrating even the most complex cluster configurations, with fleet-scale GitOps bootstrap.*

- 🔷 **[klu](https://github.com/iancaseydouglas/klu)** *Multi-cluster Kubernetes control platform that runs anywhere: a kind management cluster runs Cluster API and Flux, so the same control cluster builds fleets locally or on bare metal, AWS, AKS, and GKE just by switching providers. One command wires up GitOps from OCI artifacts in a local registry (no GitHub or internet needed), Cilium ClusterMesh with global services, BGP peering, and an auto-unsealed Vault Raft cluster as the fleet's root of trust for PKI and secrets, with a VictoriaMetrics/Grafana hub collecting metrics and Hubble flows over Vault-issued TLS. Describe the fleet in config and klu builds it.*

- 🔷 **[korb](https://github.com/iancaseydouglas/korb)** *Kubernetes diagnostics as data: a read-only CLI that explains why a cluster is failing, with evidence and a fix, the same way on EKS, AKS, GKE, and bare metal. Rules and probes live in layered JSON Lines with CEL logic, so teams extend the knowledge base without touching the engine; proof of concept in progress against broken-on-purpose kind clusters.*

- 🔷 **[tfv](https://github.com/iancaseydouglas/tfvars-tools)** *Go-based CLI for streamlining Terraform IaC via hierarchical inheritance; designed for both interactive local development and automated CI/CD pipelines.*

- 🔷 **[Cluster Security Audit](https://github.com/iancaseydouglas/cluster-security-audit)** *Automated framework for K8s posture assessment and production hardening of petabyte-scale genomics data flows; enforces CIS Benchmarks and Pod Security Standards for Day Zero compliance.*

### 🛡️ Security / Identity

- 🔷 **[Modernizing Identity Perimeters](files/new_directions_in_AD.pdf)** *A reference architecture for zero-trust identity fabrics via peer-to-peer IPv6 IPsec mesh. Developed for Stanford IT's Core Infrastructure cloud initiative to deliver encrypted Domain Services across thousands of VPCs with overlapping CIDR blocks; domain controllers stay invisible until IPsec is established.*

- 🔷 **[Cloud-Native Identity Orchestration](https://github.com/iancaseydouglas/k8s-ldap)** *Partnered with Stanford IAM and Cloud teams to transition hierarchical LDAP services to K8s on EC2; implemented the stateful replication logic, automated DB restoration, and CI/CD pipelines.*

- 🔷 **[.bash_functions](https://github.com/iancaseydouglas/.bash_functions)** *Daily-driver shell toolkit of 28 Bash functions, each usable sourced or as a standalone script: AWS and Azure IAM role diffs, preview-first role copies, and privileged-access audits; secrets-to-env conversion; SSH-key-based age encryption; and multi-repo Git reporting, with a self-generating README.*

### 📊 Data / AI Engineering

- 🔷 **[Dataset Pipeline](https://github.com/iancaseydouglas/dataset_pipeline)** *Config-driven pipeline turning DataBento futures data into optimized Parquet for large-scale backtesting sweeps; switch instruments, date ranges, or environments without code changes.*

- 🔷 **[Context Forge](https://github.com/iancaseydouglas/context-forge)** *Functional pipeline that shrinks codebases by role (full, stubbed, compressed), merges them into one XML context, and caches it in Gemini so coding assistants can write against large libraries without reading their source.*

### 🌲 Personal / Passion Projects

- 🔷 **[strange.pets.comfyui](https://github.com/iancaseydouglas/strange.pets.comfyui)** *ComfyUI node pack for the Black Forest Labs FLUX.2 and Stability AI image APIs; 48 nodes generated from the vendors' OpenAPI specs, with a seed-keyed result cache, batch/sweep tooling, and a deck-agnostic tarot production pipeline driven by a scoped style cascade.*

- 🔷 **[Flux Kontext CLI](https://github.com/iancaseydouglas/flux_kontext_cli)** *Go-based CLI for Black Forest Labs' Flux Kontext Pro image API, built with functional programming principles.*

- 🔷 **[Dreamkraft](https://github.com/iancaseydouglas/dreamkraft)** *Generative AI applied to infrastructure lifecycles: automated asset pipelines and programmatic scaffolding for Architecture-as-Code.*

## ⚙️ Technical Proficiencies

**Platforms & Cloud**: Kubernetes (EKS, AKS, GKE, self-managed control plane & etcd), Cluster API, Helm, Docker, custom operators & CRDs; AWS (Organizations, EC2, VPC, IAM, KMS, Secrets Manager, Lambda); Azure (AKS, VNet, Entra ID); GCP (GKE, VPC)

**Identity & Security**: HashiCorp Vault (PKI), OpenLDAP, Kerberos v5, SAML/Shibboleth, OIDC, Active Directory, Cloud IAM & KMS, SOPS, Policy-as-Code (OPA), NIST SP 800-207 Zero Trust

**IaC & Delivery**: Terraform at scale (composable module design), GitOps (Flux CD), Ansible, Puppet, GitHub Actions, GitLab Pipelines, Jenkins

**Networking**: IPv6, certificate-authenticated IPsec (IKEv2, transport mode, NAT-T), BGP, Cilium (ClusterMesh), Istio, Gateway API, VPC/VNet (peering, VPN, Transit Gateway), DNS

**Software, Data & AI**: Python, Go, Bash, PowerShell, SQL; PostgreSQL, RDS, Redis, Kafka; Prometheus, Grafana, Fluentd, Elasticsearch, Splunk; agentic AI and LLM tooling (Claude Code, Gemini, Codex)

## 📁 Resume / Portfolio

- 📄 **Resume:** [Ian-Douglas-Resume.pdf](files/Ian-Douglas-Resume.pdf)
- 📝 **Portfolio:** [Ian-Douglas-Portfolio.pdf](files/Ian-Douglas-Portfolio.pdf)
- 📄 **Resume & Portfolio:** [Ian-Douglas-Resume-and-Portfolio.pdf](files/Ian-Douglas-Resume-and-Portfolio.pdf)

---

*In the interest of OPSEC, my online presence is exclusively on GitHub.*

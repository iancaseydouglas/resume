# IAN DOUGLAS

**Senior Platform Engineer | Cloud Security & Identity**

Colorado | Bay Area | Remote | 303-335-9358 | [iancaseydouglas@gmail.com](mailto:iancaseydouglas@gmail.com) | [github.com/iancaseydouglas](https://github.com/iancaseydouglas)

## Professional Summary

Platform and security engineer with 15+ years building secure, code-defined infrastructure on Kubernetes, AWS, Azure, GCP, and bare metal. Ships platforms as versioned releases through git-driven pipelines with just enough human-in-the-loop. Deep experience across the full lifecycle of identity and secrets infrastructure.

## Technical Proficiencies

**Platforms & Cloud**: Kubernetes (EKS, AKS, GKE, self-managed control plane & etcd), Cluster API, Helm, Docker, custom operators & CRDs; AWS (Organizations, EC2, VPC, IAM, KMS, Secrets Manager, Lambda); Azure (AKS, VNet, Entra ID); GCP (GKE, VPC)

**Identity & Security**: HashiCorp Vault (PKI), OpenLDAP, Kerberos v5, SAML/Shibboleth, OIDC, Active Directory, Cloud IAM & KMS, SOPS, Policy-as-Code (OPA), NIST SP 800-207 Zero Trust

**IaC & Delivery**: Terraform at scale (composable module design), GitOps (Flux CD), Ansible, Puppet, GitHub Actions, GitLab Pipelines, Jenkins

**Networking**: IPv6, certificate-authenticated IPsec (IKEv2, transport mode, NAT-T), BGP, Cilium (ClusterMesh), Istio, Gateway API, VPC/VNet (peering, VPN, Transit Gateway), DNS

**Software, Data & AI**: Python, Go, Bash, PowerShell, SQL; PostgreSQL, RDS, Redis, Kafka; Prometheus, Grafana, Fluentd, Elasticsearch, Splunk; agentic AI and LLM tooling (Claude Code, Gemini, Codex)

## Professional Experience

### The Motley Fool | Alexandria, VA (Remote)

*Senior Platform Engineer (Contract) | 04/2026 – Present*

- **Gateway API:** Wrote a Helm chart to migrate 100+ routes in 5 environments from Ingress to Gateway API, including routes for blue/green deployments.
- **CI/CD Migration:** Built Python tools with agentic AI to migrate 200+ repos from Jenkins to GitHub Actions; moved secrets from AWS Secrets Manager to dotenvx.

### Kings Mountain Security | Palo Alto, CA (Remote)

*Co-Founder, DevSecOps Engineer & Security Architect (Part-time) | 01/2025 – Present*

- **Zero Trust Architecture:** Architected and Developed Terraform-based "Zero Trust Capability Packages" to deliver DoD Zero Trust and NIST SP 800-207 compliance in progressive phases.

### FlowDelta Trading | Boulder, CO (Remote)

*Senior Software Engineer, Python/Data (Contract) | 01/2025 – 04/2026*

- **Backtesting Platform:** Developed a proprietary backtesting platform for a boutique trading desk, including a vectorized Monte Carlo engine for multi-dimensional parameter grid sweeps.

### ZagTech | San Jose, CA (Remote)

*Senior Platform Engineer (Contract) | 04/2024 – 12/2024*

- **Commercial Kubernetes Platform:** Engineered a proprietary Kubernetes platform on Azure (AKS), deployed across multiple enterprise clients; the firm's largest client adopted it immediately in a $250K engagement.
- **Fleet GitOps & Terraform:** Designed the Flux repository hierarchy and cluster bootstrap for AKS fleets, and a novel Terraform design for ordering complex clusters from a menu of profiles and feature sets ([Kate's Kitchen](https://github.com/iancaseydouglas/kates-kitchen)).
- **Azure Networking & Cost:** Designed client connectivity (VNet peering, site-to-site VPN, hub transit routing) and rightsized infrastructure to client cost targets.

### Invitae Biosciences | San Francisco, CA (Remote)

*Senior Platform Engineer | 07/2023 – 04/2024*

- **Research Compute Platform:** Owned operations and feature development for a genomics research platform on self-managed Kubernetes and EKS (dozens of production clusters, five environments) on a 5 person team.
- **Cluster Hardening:** Built a Python tool to audit every PodSecurityPolicy across clusters against the Pod Security Standards, enabling the move to Pod Security Admission ([Cluster Security Audit](https://github.com/iancaseydouglas/cluster-security-audit)).
- **Secrets Management Architecture:** Designed least-privilege secrets management using SOPS, AWS KMS, Shamir secret sharing.

### Pearson | London, UK (Remote)

*Senior Cloud Platforms Engineer | 09/2019 – 08/2021*

- **Kubernetes Platform:** Operated and evolved Pearson's self-managed Kubernetes platform on AWS (own control plane, etcd, Vault PKI) for 400+ dev teams, with daily platform releases; wrote 30+ Terraform modules. The platform was load-tested to 8.5M concurrent users at 150–250 ms ([case study](https://github.com/iancaseydouglas/resume/blob/main/files/bitesize/transforming-the-worlds-largest-education-company-with-kubernetes.pdf)).
- **Platform Release Pipeline:** Maintained and extended a 121-job GitHub Actions pipeline promoting 14 versioned components (full-stack Kubernetes control plane on EC2) through eight clusters to two production regions, gated by tests, automated ServiceNow change requests, and human in the loop.
- **Centralized Logging:** Built a new log aggregation service as one of two engineers (Fluentd, Python, AWS Lambda, feeding Elasticsearch and Splunk).
- **Reusable Platform & Operators:** Generalized Bitesize's code modules into a white-box platform offering, as part of a small team; co-developed Go-based operators and CRDs that provisioned most AWS services.

### Stanford University | Palo Alto, CA

*Windows Infrastructure Architect, then DevOps Engineer | 12/2015 – 09/2019*

- **Identity Modernization:** Owned the OpenLDAP modernization within the IAM team's move of the authentication stack (Kerberos/Heimdal, Shibboleth) onto Kubernetes: master/replica StatefulSets with automated restores and lifecycle automation, running in production as the directory for the entire university.
- **Zero Trust Active Directory:** Designed and deployed Active Directory in AWS over IPv6 with certificate-authenticated IPsec, letting client VPCs with overlapping address space reach domain controllers without peering or VPN ([paper](https://github.com/iancaseydouglas/resume/blob/main/files/new_directions_in_AD.pdf)).
- **Cloud Migration:** Delivered IaC and GKE-backed CI/CD that moved core services, including Puppet, to Google cloud and AWS.
- **Secrets Infrastructure:** Ran multi-tenant HashiCorp Vault as one of a three-person team: PKI automation, multi-tenant secrets store, authentication proxies.

### *Gazillion Entertainment (Marvel Heroes) | Foster City, CA*

*DevOps Engineer | 06/2014 – 12/2015*

- **Cluster Operations:** Built database and cluster automations for an MMO with 40k+ DAU and weekly releases.

### *Two Sigma Investments | New York, NY*

*Systems Engineer | 05/2012 – 06/2014*

- **Lifecycle Automation:** Deployed and configured bare-metal servers and 1000+ secure workstations.

### *Columbia University | New York, NY*

*Systems Engineer | 06/2010 – 05/2012*

- **Infrastructure Operations:** Ran databases, ESX, storage, and VM infra for 22 libraries.

## Education

**University of Denver**

BA, Mathematics & Philosophy (Double Major)

# Awesome-Public-Cloud-Computing

# Top Public Cloud Computing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on IaaS Platforms, Cloud Management Stacks & Self-Hosted Infrastructure*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Public Cloud Computing**. These tools provide on-demand compute, storage, and networking resources—either as managed public cloud services (AWS, Azure, GCP) or as self-hosted cloud infrastructure platforms (OpenStack, CloudStack, OpenNebula) that let you build public-cloud-like environments on your own hardware.

**Examples** include Oracle Cloud, AWS, Microsoft Azure, Google Cloud Platform, IBM Cloud, Alibaba Cloud, DigitalOcean, Vultr, Linode, OVHcloud, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature and enterprise-grade open-source foundation** for building private and public cloud infrastructure. **OpenStack** is the most widely deployed open-source cloud infrastructure software, with the 2026.2 "Hibiscus" release adding confidential computing (AMD SEV-SNP, Intel TDX) and expanded AI workload support . **Apache CloudStack** offers similar IaaS scope with a smaller community and simpler installation , while **OpenNebula** targets sovereign and hybrid cloud use cases . The gap versus hyperscalers is global footprint, managed services breadth, and the operational staffing commitment—OpenStack and CloudStack typically require a team of 3+ generalists across network, storage, and identity .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Amazon Web Services (AWS)](https://aws.amazon.com/)**  
  The largest public cloud provider with the broadest service catalog spanning compute (EC2), storage (S3), databases (RDS), and AI/ML services. Usage-based pricing with no upfront commitment.

- **[Microsoft Azure](https://azure.microsoft.com/)**  
  Microsoft's public cloud with deep integration into the Microsoft ecosystem (Active Directory, Office 365, Windows Server). Strong enterprise presence and hybrid cloud capabilities.

- **[Google Cloud Platform (GCP)](https://cloud.google.com/)**  
  Google's public cloud with strengths in data analytics (BigQuery), Kubernetes (GKE), and AI/ML services. Usage-based pricing.

- **[Oracle Cloud Infrastructure (OCI)](https://www.oracle.com/cloud/)**  
  Oracle's public cloud with a focus on enterprise workloads, databases (Autonomous Database), and Oracle applications. Competitive pricing for compute and storage.

- **[IBM Cloud](https://www.ibm.com/cloud)**  
  IBM's public cloud with strengths in enterprise AI (watsonx), mainframe integration, and regulated industries.

- **[Alibaba Cloud](https://www.alibabacloud.com/)**  
  The dominant public cloud in China and Asia-Pacific, with global regions. Strong for businesses operating in or expanding into Asian markets.

- **[DigitalOcean](https://www.digitalocean.com/)**  
  Developer-friendly cloud with simplified pricing (Droplets, Spaces, Kubernetes). Popular for small teams, startups, and individual developers.

- **[Vultr](https://www.vultr.com/)**  
  Independent cloud provider with global regions and competitive pricing for compute instances. Positioned as an alternative to the hyperscalers for straightforward IaaS.

- **[Linode (Akamai)](https://www.linode.com/)**  
  Cloud computing platform with predictable pricing and a developer-focused interface; now part of Akamai's cloud portfolio.

- **[OVHcloud](https://www.ovhcloud.com/)**  
  European cloud provider with a focus on data sovereignty, competitive pricing, and a broad range of bare metal, VPS, and public cloud offerings.

## Open-Source GitHub Projects

- **[OpenStack](https://github.com/openstack)**  
  The most widely deployed open-source cloud infrastructure software (Apache 2.0) . The 2026.2 "Hibiscus" release adds confidential computing with AMD SEV-SNP and Intel TDX, expanded GPU/vGPU management via Nova and Cyborg, and support for Weka and Lustre parallel filesystems for AI/HPC workloads . **Operational cost**: Requires a team of ~3+ generalists across network, storage, and identity for production deployments . **Best for**: large-scale private and public clouds where self-service, multi-tenancy, and API-driven infrastructure are required.

- **[Apache CloudStack](https://github.com/apache/cloudstack)**  
  Open-source IaaS platform (Apache 2.0) with similar scope to OpenStack but a **smaller community and simpler installation** . Release 4.23 adds KVM backup on secondary storage, NetApp ONTAP support, Veeam integration, Keycloak OAuth, and scheduled autoscaling . Supports KVM, VMware, XenServer, and XCP-ng hypervisors . **Best for**: organizations wanting OpenStack-like capabilities with lower operational complexity.

- **[OpenNebula](https://github.com/OpenNebula/one)**  
  Open-source cloud management platform (Apache 2.0) for sovereign and hybrid cloud deployments . Supports KVM, VMware, and Firecracker hypervisors; positioned as a VMware alternative with a smaller community than OpenStack or CloudStack . **Best for**: mid-complexity hybrid cloud deployments where sovereignty and simplicity matter more than ecosystem breadth.

- **[Proxmox VE](https://github.com/proxmox/pve-manager)**  
  Open-source virtualization platform (AGPLv3) combining KVM and LXC with software-defined storage and networking . **Wins** for small teams on tight budgets and data sovereignty scenarios; **weak** for Kubernetes-native workloads . Requires a subscription for the enterprise repository (€120–1,100 per socket/year), though the free repository is available . **Best for**: small to mid-sized private clouds and virtualization where ease of use matters more than hyperscale capabilities.

- **[Ceph](https://github.com/ceph/ceph)**  
  Distributed storage system providing object (RADOS Gateway/S3), block, and file storage. The most mature open-source S3-compatible storage with broader API support than alternatives, but **higher operational complexity** and hardware requirements (ceph-mon/ceph-mgr nodes perform well with 64GB RAM, scaling to 128GB when ceph-osd count exceeds hundreds) . **Best for**: large-scale cloud storage backends where S3 API parity and stability guarantees are required.

- **[Garage](https://github.com/deuxfleurs-org/garage)**  
  Lightweight distributed S3-compatible object storage (v2.3.0, April 2026). Positioned as a **middle ground between Ceph's complexity and simpler non-distributed tools**; system requirements target CPUs from the past 10 years and a minimum of 1GB memory . **Best for**: small-scale operators wanting distributed fault tolerance without Ceph's operational burden.

### Additional Strong Open-Source Options

- **OpenFaaS** — Serverless functions framework for Kubernetes (25,600+ stars); simpler than Knative for function use cases .
- **Fission** — Kubernetes-native FaaS with ~100ms cold starts via warm pools; lighter to operate than Knative, which requires a networking layer (Istio, Kourier, or Contour) .
- **Knative** — Kubernetes-based serverless platform with scale-to-zero and CloudEvents eventing; more complete foundation for platform building but higher operational weight .

**Frameworks for building custom systems**: For a **full IaaS cloud** with self-service and multi-tenancy, **OpenStack** is the most complete open-source option, backed by the largest ecosystem and active development . For **simpler IaaS deployment**, **Apache CloudStack** covers similar ground with lower operational overhead . For **sovereign/hybrid cloud**, **OpenNebula** targets that use case specifically . For **small teams on tight budgets** or straightforward virtualization, **Proxmox VE** wins on ease of use and cost . For **cloud storage**, **Ceph** provides the most mature S3-compatible backend at scale, while **Garage** offers a simpler distributed alternative . For **serverless on Kubernetes**, **OpenFaaS** or **Fission** are lighter than Knative . None of these replicate the global footprint, managed service breadth, or zero-operations model of AWS, Azure, or GCP.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Public cloud vs. private cloud platforms**: AWS, Azure, GCP, and the other SaaS providers are **managed public clouds**—you consume their infrastructure. OpenStack, CloudStack, OpenNebula, and Proxmox are **software platforms** for building your own cloud on hardware you own or control. These are not interchangeable; choosing open-source means taking on operational responsibility.
- **Operational cost is the hidden factor**: OpenStack and CloudStack installations are described as "the easy part" compared to standing commitments of release cadence, upgrades, tenant support, and chargeback—typically requiring ~3 or more generalists .
- **Proxmox VE licensing**: The free repository exists but Proxmox does not recommend it for production; subscription pricing ranges from €120 (Community) to €1,100 (Premium) per socket per year .
- **Ceph vs. Garage tradeoff**: Ceph offers broader S3 API support but higher operational cost; Garage is simpler but newer and less feature-complete .

---

**Made for cloud architects, platform engineers, and IT teams evaluating public cloud and self-hosted IaaS options.**  
Let's make cloud infrastructure choices more open, cost-aware, and honestly scoped.

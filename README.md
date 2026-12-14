# Awesome-Public-Cloud-Computing ☁️

<div align="center">

![Awesome-Public-Cloud-Computing Banner](assets/banner.svg)

</div>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Public-Cloud-Computing?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Public-Cloud-Computing?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Public-Cloud-Computing?style=flat-square&logo=github&color=red" alt="Issues"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Public-Cloud-Computing?style=flat-square&logo=github&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Public-Cloud-Computing?style=flat-square&color=orange" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

## Top Public Cloud Computing Ecosystem 🌐

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on IaaS Platforms, Cloud Management Stacks & Self-Hosted Infrastructure*  

**Last updated: March 2026** 📅

This repository tracks notable **SaaS platforms** and **open-source projects** for **Public Cloud Computing**. These tools provide on-demand compute, storage, and networking resources—either as managed public cloud services (AWS, Azure, GCP) or as self-hosted cloud infrastructure platforms (OpenStack, CloudStack, OpenNebula) that let you build public-cloud-like environments on your own hardware. 🏗️

**Examples** include Oracle Cloud, AWS, Microsoft Azure, Google Cloud Platform, IBM Cloud, Alibaba Cloud, DigitalOcean, Vultr, Linode, OVHcloud, and their open-source equivalents (the category leaders and notable projects). 🏢

**Open-source emphasis**: This category has a **mature and enterprise-grade open-source foundation** for building private and public cloud infrastructure. **OpenStack** is the most widely deployed open-source cloud infrastructure software, with the 2026.2 "Hibiscus" release adding confidential computing (AMD SEV-SNP, Intel TDX) and expanded AI workload support. **Apache CloudStack** offers similar IaaS scope with a smaller community and simpler installation, while **OpenNebula** targets sovereign and hybrid cloud use cases. The gap versus hyperscalers is global footprint, managed services breadth, and the operational staffing commitment—OpenStack and CloudStack typically require a team of 3+ generalists across network, storage, and identity. 🔧

---

## 📊 Sector Overview & Market Dynamics

The **global public cloud services market** is estimated at **$675B+ (2024)** and projected to reach **$1.2T+ by 2028** (CAGR ~15-18%). The IaaS segment alone represents ~$150B+ annually. 📈

The sector is **moderately concentrated** with a **winner-take-most dynamic** at the hyperscaler tier (AWS, Azure, GCP capture ~65%+ of global cloud spend), while the **mid-market and alternative providers** (DigitalOcean, Vultr, Linode, OVHcloud, Oracle, IBM, Alibaba) form a competitive fragmented layer. Open-source cloud platforms (OpenStack, CloudStack, OpenNebula) serve a distinct sovereign/private-cloud niche with strong enterprise adoption but minimal public-cloud market share. 🎯

---

## Table of Contents 📋

- [SaaS/Hosted Platforms](#saashosted-platforms-️)
- [Open-Source GitHub Projects](#open-source-github-projects-⭐)
- [How to Contribute](#how-to-contribute-🤝)
- [Disclaimer](#disclaimer-⚠️)
- [Star History](#star-history-📈)
- [Support](#support-☕)

---

## SaaS/Hosted Platforms ☁️

| Provider | Starting Price (Compute) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|----------|-------------------------|-------------------------|----------------------------------|-------------|
| **[Amazon Web Services (AWS)](https://aws.amazon.com/)** | $0.0042/hr (t4g.micro) ~$3.06/mo | **12 months**: 750 hrs/mo t2/t3.micro (Linux/Windows), 5 GB S3, 15 GB bandwidth, 1M Lambda reqs, 25 GB DynamoDB. **Always Free**: 1M Lambda reqs/mo, 1 GB CloudFront, 10 GB S3 Glacier | **$580B+ revenue (2024)** · **$2.0T+ market cap** | The largest public cloud provider with the broadest service catalog spanning compute (EC2), storage (S3), databases (RDS), and AI/ML services. Pay-as-you-go with no upfront commitment. 🏆 |
| **[Microsoft Azure](https://azure.microsoft.com/)** | $0.004/hr (B1s) ~$2.88/mo | **12 months**: 750 hrs/mo B1s VM, 5 GB LRS Blob, 15 GB bandwidth, 1M Functions reqs, 250 GB SQL DB. **Always Free**: 1M Functions reqs/mo, 5 GB Cosmos DB, 100 GB DNS queries | **$245B+ Intelligent Cloud revenue (2024)** · **$3.1T+ market cap** | Microsoft's public cloud with deep integration into the Microsoft ecosystem (Active Directory, Office 365, Windows Server). Strong enterprise presence and hybrid cloud capabilities. 🪟 |
| **[Google Cloud Platform (GCP)](https://cloud.google.com/)** | $0.006/hr (e2-micro) ~$4.32/mo | **12 months**: $300 credit. **Always Free**: 1 f1-micro VM/mo (US regions), 5 GB Regional Storage, 1 GB egress, 2M Cloud Run reqs, 1 GB Firestore, 10 GB Pub/Sub | **$43B+ Cloud revenue (2024)** · **$2.1T+ market cap (Alphabet)** | Google's public cloud with strengths in data analytics (BigQuery), Kubernetes (GKE), and AI/ML services. Sustained-use discounts and committed-use contracts. 🔍 |
| **[Oracle Cloud Infrastructure (OCI)](https://www.oracle.com/cloud/)** | $0.0058/hr (VM.Standard.E2.1.Micro) ~$4.18/mo | **Always Free (No expiry)**: 2 AMD VMs (1/8 OCPU, 1 GB RAM), 4 Arm VMs (3 GHz, 24 GB RAM), 200 GB Block Volumes, 10 TB egress, 2 Autonomous DBs (20 GB each), 5 TB Object Storage | **$50B+ Cloud revenue (2024)** · **$450B+ market cap** | Oracle's public cloud with a focus on enterprise workloads, databases (Autonomous Database), and Oracle applications. Consistently lowest compute pricing among hyperscalers. 🗄️ |
| **[IBM Cloud](https://www.ibm.com/cloud)** | $0.021/hr (bx2-2x8) ~$15.12/mo | **Always Free (Lite tier)**: 256 MB Cloud Foundry memory, 1 GB Object Storage, 5 TB bandwidth, 1 Kubernetes cluster (free tier), 5M API Connect calls, 100 GB Cloudant | **$60B+ total revenue (2024)** · **$190B+ market cap** | IBM's public cloud with strengths in enterprise AI (watsonx), mainframe integration, and regulated industries. Strong hybrid cloud story with Red Hat OpenShift. 🔵 |
| **[Alibaba Cloud](https://www.alibabacloud.com/)** | $0.003/hr (ecs.t6-c1m1.large) ~$2.16/mo | **12 months**: 1 ECS instance (1 vCPU, 1 GB), 40 GB SSD, 1 TB egress. **Always Free**: 1 GB Object Storage, 1 GB CDN, 1M Function Compute invocations | **$14B+ Cloud revenue (2024)** · **$200B+ market cap (Alibaba Group)** | The dominant public cloud in China and Asia-Pacific, with global regions. Strong for businesses operating in or expanding into Asian markets. 🇨🇳 |
| **[DigitalOcean](https://www.digitalocean.com/)** | $4.00/mo (Basic Droplet 1 vCPU, 1 GB RAM, 25 GB SSD) | **$200 credit for 60 days**. No permanent free tier. Community tutorials and 1-click apps included. | **$700M+ revenue (2024)** · **$3.5B+ market cap** | Developer-friendly cloud with simplified flat pricing (Droplets, Spaces, Kubernetes, App Platform). Popular for small teams, startups, and individual developers. 🐳 |
| **[Vultr](https://www.vultr.com/)** | $2.50/mo (Cloud Compute 1 vCPU, 0.5 GB RAM, 10 GB NVMe) | **$100 credit for 30 days** (new accounts). **Always Free**: 1 Cloud Compute instance (1 vCPU, 0.5 GB) in select regions via Vultr Free Tier program (limited availability). | **$200M+ revenue (est. 2024)** · **$3.5B+ valuation (2023)** | Independent cloud provider with 32+ global regions and competitive pricing for compute instances. Positioned as an alternative to hyperscalers for straightforward IaaS. ⚡ |
| **[Linode (Akamai)](https://www.linode.com/)** | $5.00/mo (Nanode 1 vCPU, 1 GB RAM, 25 GB SSD) | **$100 credit for 60 days**. No permanent free tier. Now part of Akamai's cloud portfolio with expanded edge network. | **$100M+ revenue (est. pre-acquisition)** · **Acquired by Akamai ($900M, 2022)** | Cloud computing platform with predictable pricing and developer-focused interface. Part of Akamai's Connected Cloud with 4,200+ edge locations. 🔗 |
| **[OVHcloud](https://www.ovhcloud.com/)** | €3.59/mo (~$3.90) (VPS Starter 1 vCPU, 2 GB RAM, 20 GB SSD) | **30-day free trial** on Public Cloud (no credit card). **Always Free**: 1 VPS Starter for 12 months (promotional), 100 GB Object Storage, 10 GB Private Network. | **€850M+ revenue (2024)** · **€3.5B+ market cap (Euronext)** | European cloud provider with a focus on data sovereignty, competitive pricing, and a broad range of bare metal, VPS, and public cloud offerings. 33 data centers globally. 🇪🇺 |

> **Table sorted by Company Size (Revenue/Market Cap) — Descending** 📊

---

## Open-Source GitHub Projects ⭐

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| <a href="https://github.com/openstack/openstack"><img src="https://img.shields.io/github/stars/openstack/openstack?style=social&label=OpenStack&color=white" alt="OpenStack Stars"/></a> | ![](https://img.shields.io/github/stars/openstack/openstack?style=flat-square&color=gold) | **OpenStack** (Apache 2.0) — The most widely deployed open-source cloud infrastructure software. The 2026.2 "Hibiscus" release adds confidential computing with AMD SEV-SNP and Intel TDX, expanded GPU/vGPU management via Nova and Cyborg, and support for Weka and Lustre parallel filesystems for AI/HPC workloads. **Operational cost**: Requires a team of ~3+ generalists across network, storage, and identity for production deployments. **Best for**: large-scale private and public clouds where self-service, multi-tenancy, and API-driven infrastructure are required. |
| <a href="https://github.com/ceph/ceph"><img src="https://img.shields.io/github/stars/ceph/ceph?style=social&label=Ceph&color=white" alt="Ceph Stars"/></a> | ![](https://img.shields.io/github/stars/ceph/ceph?style=flat-square&color=gold) | **Ceph** (LGPL-2.1) — Distributed storage system providing object (RADOS Gateway/S3), block, and file storage. The most mature open-source S3-compatible storage with broader API support than alternatives, but **higher operational complexity** and hardware requirements (ceph-mon/ceph-mgr nodes perform well with 64GB RAM, scaling to 128GB when ceph-osd count exceeds hundreds). **Best for**: large-scale cloud storage backends where S3 API parity and stability guarantees are required. |
| <a href="https://github.com/OpenFaaS/openfaas"><img src="https://img.shields.io/github/stars/OpenFaaS/openfaas?style=social&label=OpenFaaS&color=white" alt="OpenFaaS Stars"/></a> | ![](https://img.shields.io/github/stars/OpenFaaS/openfaas?style=flat-square&color=gold) | **OpenFaaS** (MIT) — Serverless functions framework for Kubernetes (25,600+ stars); simpler than Knative for function use cases. Built-in metrics, auto-scaling, and supports any container as a function. |
| <a href="https://github.com/knative/serving"><img src="https://img.shields.io/github/stars/knative/serving?style=social&label=Knative&color=white" alt="Knative Stars"/></a> | ![](https://img.shields.io/github/stars/knative/serving?style=flat-square&color=gold) | **Knative** (Apache 2.0) — Kubernetes-based serverless platform with scale-to-zero and CloudEvents eventing; more complete foundation for platform building but higher operational weight. Requires a networking layer (Istio, Kourier, or Contour). |
| <a href="https://github.com/apache/cloudstack"><img src="https://img.shields.io/github/stars/apache/cloudstack?style=social&label=Apache%20CloudStack&color=white" alt="CloudStack Stars"/></a> | ![](https://img.shields.io/github/stars/apache/cloudstack?style=flat-square&color=gold) | **Apache CloudStack** (Apache 2.0) — Open-source IaaS platform with similar scope to OpenStack but a **smaller community and simpler installation**. Release 4.23 adds KVM backup on secondary storage, NetApp ONTAP support, Veeam integration, Keycloak OAuth, and scheduled autoscaling. Supports KVM, VMware, XenServer, and XCP-ng hypervisors. **Best for**: organizations wanting OpenStack-like capabilities with lower operational complexity. |
| <a href="https://github.com/OpenNebula/one"><img src="https://img.shields.io/github/stars/OpenNebula/one?style=social&label=OpenNebula&color=white" alt="OpenNebula Stars"/></a> | ![](https://img.shields.io/github/stars/OpenNebula/one?style=flat-square&color=gold) | **OpenNebula** (Apache 2.0) — Open-source cloud management platform for sovereign and hybrid cloud deployments. Supports KVM, VMware, and Firecracker hypervisors; positioned as a VMware alternative with a smaller community than OpenStack or CloudStack. **Best for**: mid-complexity hybrid cloud deployments where sovereignty and simplicity matter more than ecosystem breadth. |
| <a href="https://github.com/fission/fission"><img src="https://img.shields.io/github/stars/fission/fission?style=social&label=Fission&color=white" alt="Fission Stars"/></a> | ![](https://img.shields.io/github/stars/fission/fission?style=flat-square&color=gold) | **Fission** (Apache 2.0) — Kubernetes-native FaaS with ~100ms cold starts via warm pools; lighter to operate than Knative, which requires a networking layer (Istio, Kourier, or Contour). |
| <a href="https://github.com/proxmox/pve-manager"><img src="https://img.shields.io/github/stars/proxmox/pve-manager?style=social&label=Proxmox%20VE&color=white" alt="Proxmox VE Stars"/></a> | ![](https://img.shields.io/github/stars/proxmox/pve-manager?style=flat-square&color=gold) | **Proxmox VE** (AGPLv3) — Open-source virtualization platform combining KVM and LXC with software-defined storage and networking. **Wins** for small teams on tight budgets and data sovereignty scenarios; **weak** for Kubernetes-native workloads. Requires a subscription for the enterprise repository (€120–1,100 per socket/year), though the free repository is available. **Best for**: small to mid-sized private clouds and virtualization where ease of use matters more than hyperscale capabilities. |
| <a href="https://github.com/deuxfleurs-org/garage"><img src="https://img.shields.io/github/stars/deuxfleurs-org/garage?style=social&label=Garage&color=white" alt="Garage Stars"/></a> | ![](https://img.shields.io/github/stars/deuxfleurs-org/garage?style=flat-square&color=gold) | **Garage** (AGPL-3.0) — Lightweight distributed S3-compatible object storage (v2.3.0, April 2026). Positioned as a **middle ground between Ceph's complexity and simpler non-distributed tools**; system requirements target CPUs from the past 10 years and a minimum of 1GB memory. **Best for**: small-scale operators wanting distributed fault tolerance without Ceph's operational burden. |
| <a href="https://github.com/harvester/harvester"><img src="https://img.shields.io/github/stars/harvester/harvester?style=social&label=Harvester&color=white" alt="Harvester Stars"/></a> | ![](https://img.shields.io/github/stars/harvester/harvester?style=flat-square&color=gold) | **Harvester** (Apache 2.0) — Open-source hyperconverged infrastructure (HCI) platform built on Kubernetes, KubeVirt, and Longhorn. Rancher-backed, designed for bare-metal virtualization with GitOps workflows. **Best for**: edge and branch-office deployments needing VM + container convergence. |
| <a href="https://github.com/cloudfoundry/cf-deployment"><img src="https://img.shields.io/github/stars/cloudfoundry/cf-deployment?style=social&label=Cloud%20Foundry&color=white" alt="Cloud Foundry Stars"/></a> | ![](https://img.shields.io/github/stars/cloudfoundry/cf-deployment?style=flat-square&color=gold) | **Cloud Foundry** (Apache 2.0) — Industry-standard Platform-as-a-Service (PaaS) for multi-cloud app deployment. Supports buildpacks, Docker images, and service brokers. Used by enterprise for 12-factor app deployments. |
| <a href="https://github.com/rancher/rancher"><img src="https://img.shields.io/github/stars/rancher/rancher?style=social&label=Rancher&color=white" alt="Rancher Stars"/></a> | ![](https://img.shields.io/github/stars/rancher/rancher?style=flat-square&color=gold) | **Rancher** (GPL-2.0) — Complete Kubernetes management platform with multi-cluster operations, centralized auth, and app marketplace. SUSE-backed, widely used for hybrid/multi-cluster Kubernetes fleet management. |
| <a href="https://github.com/longhorn/longhorn"><img src="https://img.shields.io/github/stars/longhorn/longhorn?style=social&label=Longhorn&color=white" alt="Longhorn Stars"/></a> | ![](https://img.shields.io/github/stars/longhorn/longhorn?style=flat-square&color=gold) | **Longhorn** (Apache 2.0) — Cloud-native distributed block storage for Kubernetes. Lightweight, reliable, and easy to operate. CSI-compatible with backup/restore, snapshots, and DR. CNCF Graduated project. |
| <a href="https://github.com/minio/minio"><img src="https://img.shields.io/github/stars/minio/minio?style=social&label=MinIO&color=white" alt="MinIO Stars"/></a> | ![](https://img.shields.io/github/stars/minio/minio?style=flat-square&color=gold) | **MinIO** (AGPL-3.0) — High-performance, S3-compatible object storage. Kubernetes-native, erasure coding, bit-rot protection, and multi-site replication. The de facto standard for S3 on-prem. |
| <a href="https://github.com/seaweedfs/seaweedfs"><img src="https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&label=SeaweedFS&color=white" alt="SeaweedFS Stars"/></a> | ![](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=flat-square&color=gold) | **SeaweedFS** (Apache 2.0) — Distributed file system and object store with O(1) disk seek, POSIX mount, S3 API, and multi-dc replication. Simpler than Ceph, scales to billions of files. |

> **Table sorted by GitHub_Stars — Descending** ⭐

### Additional Notable Open-Source Options

- **KubeVirt** — Virtualization API for Kubernetes (run VMs alongside containers) ⭐
- **OpenEBS** — Container-attached storage for Kubernetes stateful workloads ⭐
- **Rook** — Storage orchestrator for Ceph, EdgeFS, NFS on Kubernetes ⭐
- **Vitastor** — High-performance distributed block storage (Ceph alternative) ⭐
- **OpenIO** — Object storage optimized for AI/ML workloads ⭐

**Frameworks for building custom systems**: For a **full IaaS cloud** with self-service and multi-tenancy, **OpenStack** is the most complete open-source option, backed by the largest ecosystem and active development. For **simpler IaaS deployment**, **Apache CloudStack** covers similar ground with lower operational overhead. For **sovereign/hybrid cloud**, **OpenNebula** targets that use case specifically. For **small teams on tight budgets** or straightforward virtualization, **Proxmox VE** wins on ease of use and cost. For **cloud storage**, **Ceph** provides the most mature S3-compatible backend at scale, while **Garage**, **MinIO**, and **SeaweedFS** offer simpler distributed alternatives. For **serverless on Kubernetes**, **OpenFaaS** or **Fission** are lighter than Knative. For **Kubernetes-native storage**, **Longhorn**, **OpenEBS**, and **Rook** provide robust options. None of these replicate the global footprint, managed service breadth, or zero-operations model of AWS, Azure, or GCP. 🏗️

---

## How to Contribute 🤝

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing, free tier, company size, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Public cloud vs. private cloud platforms**: AWS, Azure, GCP, and the other SaaS providers are **managed public clouds**—you consume their infrastructure. OpenStack, CloudStack, OpenNebula, and Proxmox are **software platforms** for building your own cloud on hardware you own or control. These are not interchangeable; choosing open-source means taking on operational responsibility.
- **Operational cost is the hidden factor**: OpenStack and CloudStack installations are described as "the easy part" compared to standing commitments of release cadence, upgrades, tenant support, and chargeback—typically requiring ~3 or more generalists.
- **Proxmox VE licensing**: The free repository exists but Proxmox does not recommend it for production; subscription pricing ranges from €120 (Community) to €1,100 (Premium) per socket per year.
- **Ceph vs. Garage vs. MinIO tradeoff**: Ceph offers broader S3 API support but higher operational cost; Garage is simpler but newer and less feature-complete; MinIO is Kubernetes-native and performant but single-tenant focused.
- **Pricing & Free Tier data**: All pricing and free tier information is accurate as of **March 2026** and subject to change. Always verify on provider websites before making decisions.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Public-Cloud-Computing&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Public-Cloud-Computing&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Public-Cloud-Computing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Public-Cloud-Computing&type=date&legend=top-left)

---

## Support ☕

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps maintain and expand this resource for cloud architects, platform engineers, and IT teams evaluating public cloud and self-hosted IaaS options. Thank you! 🙏

---

<div align="center">

**Made for cloud architects, platform engineers, and IT teams evaluating public cloud and self-hosted IaaS options.**  

Let's make cloud infrastructure choices more open, cost-aware, and honestly scoped. 🚀

</div>

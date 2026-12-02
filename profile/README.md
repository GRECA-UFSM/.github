# GRECA-UFSM

**Computer Networks, Cybersecurity and Network Management Research Group**

**Grupo de Redes e Computação Aplicada (GRECA)** | [Federal University of Santa Maria (UFSM)](https://www.ufsm.br/), Brazil

GRECA-UFSM is a computer science research group led by Prof. Carlos Raniery Paula dos Santos at the Federal University of Santa Maria (Universidade Federal de Santa Maria — UFSM). We investigate how programmable networks and artificial intelligence can improve the security, management, observability, and automation of networked systems.

Our research spans programmable data planes (P4, eBPF/XDP), network and service management, information flow control (IFC), in-network intrusion detection, network telemetry, network digital twins, large language models (LLMs) for network automation, and synthetic network traffic generation. We develop experimentally evaluated systems, algorithms, open research software, and reproducible scientific artifacts.

> **Prospective students:** We welcome expressions of interest from undergraduate and graduate students interested in computer networks, cybersecurity, artificial intelligence, and systems research. See [Research opportunities](#research-lines-and-opportunities-for-students) for current research directions.

**[Publications](#selected-publications-and-research-artifacts)** · **[Research lines](#research-lines-and-opportunities-for-students)** · **[Open-source research](#open-science-and-reproducible-research)** · **[Group leader](#group-leader)** · **[Collaborations](#academic-collaborations)** · **[Join GRECA](#how-to-apply)** · **[Contact](#contact)**

---

## Selected Publications and Research Artifacts

Recent peer-reviewed conference papers by GRECA-UFSM researchers and collaborators. Each entry provides the original article title, authors, publication venue, year, research context, and links to the official record and available research artifacts. Use the DOI to identify and cite the published paper; consult the linked bibliography or publication record to export citation metadata to BibTeX, Zotero, EndNote, or other reference managers. For papers awaiting a verified proceedings record, we provide the official conference program.

### InFlow - Bringing Information Flow Control to the Data Plane: Design and Enforcement with P4

Lorenzo Facco Comunello, Muriel F. Franco, Weverton Cordeiro, and Carlos Raniery P. dos Santos.  
*22nd International Conference on Network and Service Management (CNSM 2026).*

InFlow studies information flow control (IFC) in programmable data planes using P4. It combines network-level confidentiality and integrity labels with policy compilation and packet-level enforcement. Relevant to research on information flow security, distributed access control, in-network security, and programmable switches.

[Official conference program](https://cnsm-conf.org/2026/program.html) | [Source code and reproducibility artifacts](https://github.com/GRECA-UFSM/InFlow)

*Proceedings record and full-text link not yet verified.*

### ORPHEUS: Lightweight IFC with Forward and Backward Validation for Microservice Dataflows

Augusto P. Frigo, Muriel Figueredo Franco, Weverton Cordeiro, and Carlos Raniery Paula dos Santos.  
*2026 IEEE Network Operations and Management Symposium (NOMS 2026), pp. 1–6.*

ORPHEUS implements lightweight information flow control (IFC) for microservice architectures, combining confidentiality and integrity policies with forward and backward validation of inter-service dataflows. Relevant to microservice security, distributed information flow control, dataflow validation, and secure distributed systems.

[IEEE Xplore](https://ieeexplore.ieee.org/document/11668144) | [DOI](https://doi.org/10.1109/NOMS69089.2026.11668144) | [Author manuscript (PDF)](https://github.com/GRECA-UFSM/orpheus/blob/main/docs/paper.pdf) | [Source code and experiments](https://github.com/GRECA-UFSM/orpheus)

### TITAN DGA: Enhancing DGA Evasiveness through a Transformer-based Autoencoder and Adversarial Self-Augmentation

Rafael C. Pregardier, Luiz A. C. Bianchi Jr., Vinicius F. Garcia, Burkhard Stiller, Luís A. L. Silva, and Carlos Raniery P. dos Santos.  
*21st International Conference on Network and Service Management (CNSM 2025), pp. 1–9.*

TITAN DGA investigates transformer-based generative modeling of domain names and the robustness of machine learning-based domain generation algorithm (DGA) detection. Relevant to DNS security, adversarial machine learning, generative adversarial networks, transformer autoencoders, and controlled cybersecurity evaluation.

[IEEE Xplore](https://ieeexplore.ieee.org/document/11297533) | [DOI](https://doi.org/10.23919/CNSM67658.2025.11297533) | [DBLP bibliographic record](https://dblp.org/rec/conf/cnsm/PregardierBFSSS25) | [Full text (PDF) — IFIP Digital Library](https://dl.ifip.org/db/conf/cnsm/cnsm2025/1571173289.pdf)

### TITAN DGA: Uma GAN Otimizada por Divergência KL com Autoencoder Baseado em Transformers para Geração de Domínios Maliciosos

Rafael C. Pregardier, Luiz A. C. Bianchi Jr., Alfredo Cossetin Neto, Vinicius Fulber-Garcia, Luis A. L. Silva, and Carlos R. P. dos Santos.  
*Brazilian Symposium on Cybersecurity (SBSeg 2025), pp. 855–870.*

This work explores transformer-based autoencoding and Kullback–Leibler divergence in generative adversarial networks for DNS security research, including malicious domain name generation and DGA detection. Published in Portuguese.

[Publication and open full text — SBC OpenLib](https://doi.org/10.5753/sbseg.2025.11400)

### 2Pack-GAN: Exploring Transfer Learning to Fine-Tune Generative Adversarial Networks for Network Packet Generation

Luiz A. C. Bianchi Jr., Rafael C. Pregardier, Luís A. L. Silva, and Carlos Raniery P. dos Santos.  
*IEEE/IFIP Network Operations and Management Symposium (NOMS 2025), pp. 1–9.*

2Pack-GAN studies transfer learning and generative adversarial networks (GANs) for synthetic network packet generation, supporting network traffic datasets and experimental workloads for network management and cybersecurity research. Relevant to packet-level traffic generation, synthetic network traffic, network traffic modeling, and data augmentation.

[IEEE Xplore](https://ieeexplore.ieee.org/document/11073639) | [DOI](https://doi.org/10.1109/NOMS57970.2025.11073639) | [DBLP bibliographic record](https://dblp.org/rec/conf/noms/BianchiPSS25)

### Citation information

> **[Download BibTeX bibliography](./publications.bib)** for the four entries with verified DOI records. For InFlow, consult the official conference program until a definitive publication record is available.

When discussing or building upon our research, please cite the corresponding original paper rather than this organization profile. Research software and datasets should also be cited when used, according to their repository-specific citation instructions.

---

## Group Leader

<img src="[profile/CarlosRaniery.jpg](https://github.com/GRECA-UFSM/.github/blob/main/profile/CarlosRaniery.jpg)" alt="Prof. Carlos Raniery Paula dos Santos, GRECA-UFSM research group leader" width="150" align="right" />

### Prof. Carlos Raniery Paula dos Santos, Ph.D.

Professor of Computer Science, Department of Applied Computing (DCOM)  
Federal University of Santa Maria (UFSM), Brazil  
Graduate Program in Computer Science (PPGCC/UFSM)  
**Email:** [csantos@inf.ufsm.br](mailto:csantos@inf.ufsm.br)

Carlos Raniery received his M.Sc. (2008) and Ph.D. (2013) in Computer Science from the Federal University of Rio Grande do Sul (UFRGS), where he subsequently conducted postdoctoral research (2013–2014). He was a visiting researcher at the IBM Thomas J. Watson Research Center, USA (2010–2011), working on IT service and security management.

His research focuses on programmable networks, network and service management, cybersecurity, in-network computing, and artificial intelligence for networked systems. He has served as Secretary of the IEEE Technical Committee on Network Operations and Management (CNOM, 2017–2023) and contributes to the organization and scientific programs of international conferences including NOMS, IM, and CNSM.

[Institutional profile](https://ufsmpublica.ufsm.br/docente/17459) | [Lattes CV](https://lattes.cnpq.br/0538173746410766) | [Scopus](https://www.scopus.com/authid/detail.uri?authorId=25654751400) | [PPGCC faculty](https://www.ufsm.br/cursos/pos-graduacao/santa-maria/ppgcc/docentes)

---

## Academic Collaborations

GRECA-UFSM collaborates with researchers from Brazilian and international institutions on network security, programmable networks, and AI for networked systems. Selected institutions represented in recent collaborative research include:

| Institution | Country | Examples of research connections |
| --- | --- | --- |
| [Federal University of Rio Grande do Sul (UFRGS)](https://www.ufrgs.br/) | Brazil | Information flow control, programmable networks, network management; Weverton Cordeiro, Alberto Egon Schaeffer-Filho |
| [Federal University of Health Sciences of Porto Alegre (UFCSPA)](https://www.ufcspa.edu.br/) | Brazil | Network and microservice security, information flow control; Muriel F. Franco |
| [Federal University of Paraná (UFPR)](https://www.ufpr.br/) | Brazil | Network security and generative machine learning; Vinicius Fulber-Garcia, Elias Procópio Duarte Junior |
| [University of Zurich (UZH)](https://www.uzh.ch/) | Switzerland | Machine learning for cybersecurity and DNS security; Burkhard Stiller |

The group welcomes new academic collaborations, joint research projects, student exchanges, and co-supervision arrangements with researchers working on related topics.

---

## Research Lines and Opportunities for Students

GRECA-UFSM welcomes students interested in undergraduate research (Iniciação Científica), final-year projects (TCC), and master's research through [PPGCC/UFSM](https://www.ufsm.br/cursos/pos-graduacao/santa-maria/ppgcc). The following research lines represent broad areas of ongoing and prospective research. Specific research questions, methods, and project scopes are defined during supervision.

### 01 — Programmable Networks and In-Network Computing

Architectures, algorithms, and systems for programmable network infrastructures, with an emphasis on flexible packet processing, distributed network functions, hardware acceleration, performance, and efficient use of computational resources.

> **Research topics:** programmable data planes, P4, eBPF/XDP, SmartNICs, programmable switches, software-defined networking (SDN), network function virtualization (NFV), in-network computing, high-performance packet processing.

### 02 — Network Security and Secure Distributed Systems

Security mechanisms for modern network infrastructures and distributed applications, covering the protection of information, security policy management, and trustworthy communication across heterogeneous computing environments.

> **Research topics:** information flow control (IFC), confidentiality and integrity, security policies, microservices, cloud-native security, distributed systems, programmable network security.

### 03 — Intelligent Cybersecurity and Threat Detection

Computational methods for understanding, detecting, and mitigating cyber threats. Research spans network and host security, security analytics, threat characterization, and the development and evaluation of intelligent defense mechanisms.

> **Research topics:** network intrusion detection systems (NIDS), anomaly detection, advanced persistent threats (APTs), multi-stage attacks, threat intelligence, security observability, automated cyber defense, DNS security.

### 04 — Artificial Intelligence for Network and Service Management

AI-assisted management of communication networks and distributed services, with an emphasis on reliable and efficient operation, network automation, performance management, and intelligent decision-making.

> **Research topics:** AI for networking, large language models (LLMs), AI agents, AIOps, intent-based networking, autonomous networks, policy-based management, network optimization, closed-loop automation.

### 05 — Network Measurement, Observability, and Digital Twins

Methods and systems for understanding network behavior and supporting the operation of complex network infrastructures, including high-performance scientific networks. Research encompasses network modeling, monitoring, measurement, analysis, and digital representations of networked systems.

> **Research topics:** in-band network telemetry (INT), network observability, network digital twins (NDTs), traffic measurement, performance diagnosis, high-speed networks, Data Transfer Nodes (DTNs), Science DMZ.

### 06 — Machine Learning for Networked Systems

Learning-based methods for network traffic analysis, security, and resource management, emphasizing practical deployment, computational efficiency, generalization, and rigorous experimental evaluation.

> **Research topics:** network traffic classification, encrypted traffic analysis, time-series analysis, resource-efficient machine learning, edge AI, knowledge distillation, feature engineering, robust machine learning.

### 07 — Generative AI and Network Data Science

Data-centric and generative approaches for studying networked systems and cybersecurity. Research covers the characterization, generation, and evaluation of network data, experimental workloads, and representative datasets for reproducible scientific research.

> **Research topics:** generative AI, generative adversarial networks (GANs), synthetic network traffic, network traffic modeling, data augmentation, dataset characterization, experimental evaluation, reproducible research.

### How to Apply

> **Undergraduate research · Final-year projects · Master’s research**

Send an email to [csantos@inf.ufsm.br](mailto:csantos@inf.ufsm.br?subject=GRECA%20-%20Research%20Opportunity) with the subject **GRECA — Research Opportunity**. Include your degree program and current stage of study, a short description of your research interests, the research line(s) that interest you, and a CV or Lattes profile. Undergraduate applicants may also include their academic transcript; prior research or programming experience may be demonstrated through a GitHub profile or relevant projects.

Applications from students with backgrounds in computer science, computer engineering, information systems, telecommunications, and related disciplines are welcome. Familiarity with programming, Linux, computer networks, or machine learning is useful; expected prerequisites vary by research topic.

Research supervision, admission, and funding are subject to institutional selection processes, supervision availability, and available scholarships. An expression of interest does not guarantee a funded position or admission.

---

## Open Science and Reproducible Research

Explore the [public GRECA-UFSM repositories](https://github.com/orgs/GRECA-UFSM/repositories). Our public repositories provide research software, experimental implementations, evaluation scripts, datasets or dataset-processing pipelines, and technical documentation where available. We aim to connect scientific publications with the artifacts required to inspect, reproduce, and extend their results.

When using GRECA research software or datasets, please cite the associated publication and follow the license and citation instructions provided by the corresponding repository. Researchers interested in reproducing experiments, reporting issues, or extending our work are welcome to contact the group or use the relevant repository's issue tracker.

---

## Contact

**GRECA — Grupo de Redes e Computação Aplicada**  
Prof. Carlos Raniery Paula dos Santos  
Department of Applied Computing (DCOM), Technology Center (CT)  
Federal University of Santa Maria (UFSM)  
Av. Roraima, 1000 — Camobi  
Santa Maria, Rio Grande do Sul, Brazil

**Email:** [csantos@inf.ufsm.br](mailto:csantos@inf.ufsm.br)  
**GitHub:** [github.com/GRECA-UFSM](https://github.com/GRECA-UFSM)  
**Graduate program:** [PPGCC/UFSM](https://www.ufsm.br/cursos/pos-graduacao/santa-maria/ppgcc)  
**University:** [ufsm.br](https://www.ufsm.br/)

---

*GRECA-UFSM — Computer Networks, Cybersecurity, Network Management, Programmable Data Planes, and AI for Networking. Santa Maria, Brazil.*

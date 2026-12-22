---
layout: col-sidebar
title: OWASP AI Bill of Materials (AIBOM)
tags: ai, security, bill-of-materials, transparency, governance
level: 2
type: documentation
pitch: Bringing transparency and security to AI model supply chains through standardized documentation
---

![OWASP AIBOM Logo](assets/images/owasp-aibom-logo.png)

# OWASP AI Bill of Materials (AIBOM) Project

> **Making AI Systems Transparent, Auditable, and Secure**

The project's full website, with blogs, meeting minutes, recordings and resources, is **[owaspaibom.org](https://owaspaibom.org/)**.

---

## What is an AIBOM?

An AI Bill of Materials (AIBOM) is a structured, machine-readable inventory of the components that make up an AI system: models, datasets, agent tools, guardrails and runtime elements. For each component it records evidence of origin, rights, integrity and evaluation.

Just as Software Bills of Materials (SBOMs) and Hardware Bills of Materials (HBOMs) brought clarity to software and hardware supply chains, an AIBOM gives visibility into how AI systems are built, trained and deployed. It helps organizations:

- Improve transparency across the AI supply chain
- Identify vulnerabilities and risks in AI components
- Track provenance and lineage of models and data
- Map AI systems to regulatory frameworks such as the EU AI Act and the NIST AI Risk Management Framework

---

## Project Releases

### OWASP AIBOM Foundations Guide v1.0 (September 2026)

The **OWASP AIBOM Foundations Guide** is the project's first major release. It is an open-source, community-developed guide that introduces the AI Bill of Materials: what an AIBOM is, why it matters and how organizations can start creating and operationalizing one.

The guide is available in four languages:

| Language | Title | Version | Download |
|---|---|---|---|
| English | OWASP AIBOM Foundations Guide | v1.0 | [PDF](https://owaspaibom.org/wp-content/uploads/2026/09/OWASP-AIBOM-Foundations-v1-0En-1.pdf) |
| Spanish (Español) | Guía de Fundamentos de OWASP AIBOM | v1.0 | [PDF](https://owaspaibom.org/wp-content/uploads/2026/09/OWASP_AIBOM_Fundamentos_v1_0_ES.pdf) |
| German (Deutsch) | OWASP AIBOM Leitfaden zu Grundlagen | v1.0 | [PDF](https://owaspaibom.org/wp-content/uploads/2026/09/OWASP-AIBOM-Foundations-v1-0DE.pdf) |
| Farsi (فارسی) | راهنمای مبانی OWASP AIBOM | v1.0 | [PDF](https://owaspaibom.org/wp-content/uploads/2026/09/OWASP-AIBOM-Foundations-v1-0-FA-1.pdf) |

All releases and whitepapers: **[owaspaibom.org/whitepapers](https://owaspaibom.org/whitepapers/)**

---

## Project Mission

The OWASP AIBOM Project establishes a comprehensive framework that:

### Identifies and Documents

- Model lineage and provenance
- Training datasets and data sources
- Model risks and vulnerabilities
- Dependencies and third-party components

### Supports Secure AI Adoption

- Enables secure deployment across industries and geographies
- Provides risk assessment and mitigation strategies
- Facilitates compliance with emerging AI regulations

### Bridges Communities

- Connects practitioners, researchers, regulators and vendors
- Promotes open collaboration and knowledge sharing
- Establishes industry-wide standards and best practices

---

## Why AIBOM Matters

As organizations rely on AI to make critical decisions and automate processes, they need to understand:

- **How models are built**: datasets, methodologies and training processes
- **Data lineage and quality**: ensuring integrity and reducing bias
- **Risk factors**: identifying potential vulnerabilities and limitations
- **Compliance requirements**: meeting regulatory and governance standards

AIBOM provides this visibility, so AI systems are **auditable**, **traceable** and **trustworthy**.

---

## Strategic Collaborations

- **OWASP CycloneDX**: defining the AIBOM format and attributes
- **OWASP AI Exchange**: supporting organizational AIBOM adoption
- **Industry standards bodies**: aligning with regulatory requirements
- **Research communities**: advancing AI transparency methods

---

## Roadmap

| Phase | Timeline | Focus |
|---|---|---|
| Phase 1: Foundation & Minimum Viable Community (MVC) | Aug 2025 – Feb 2026 | Website, Slack and meeting minutes; LinkedIn and YouTube AIBOM series; initial AIBOM tooling list; tiered sponsorship and first anchor sponsors; conference talks |
| Phase 2: Specification & Minimum Viable Standard (MVS) | Mar 2026 – May 2026 | Finalize workstreams; AI component taxonomy map; sector use cases (Automotive, Defense, Healthcare, Finance); regulator feedback loop (NIST, ENISA, EU AI Act); "What makes a good AIBOM?" quality and attestation guidance |
| Phase 3: Ecosystem Coordination & Operationalization | Jun 2026 – Sep 2026 | AIBOM generator index and spec compliance; AIBOM-to-VEX mapping; interoperability lab; automated evidence and compliance templates (EU AI Act, NIST AI RMF) |
| Phase 4: Amplification & Global Adoption | Oct 2026 onwards | International standardization (e.g. ISO/IEC fast-track); annual Global AIBOM Summit; regulatory and procurement alignment; Open Trust Framework for self-attestation |

Full roadmap: [Roadmap tab](tab_roadmap) and [owaspaibom.org/roadmap](https://owaspaibom.org/roadmap/)

---

## Workstreams

The project is organized into 10 active workstreams. Each has its own channel on OWASP Slack.

| Workstream | Focus | Slack channel |
|---|---|---|
| Requirements | Baseline requirements and dependencies for AIBOM implementation | `#project-aibom-requirements` |
| Foundational Best Practices / Operational Guide | Operational guidance and best practices for AIBOM adoption | `#project-aibom-best-practices` |
| Threat Intel | AI threat modeling, attack patterns and vulnerability tracking | `#project-aibom-threatintel` |
| Sponsorship | Partnerships and resources for project sustainability | `#project-aibom-sponsorship` |
| Integrity / Quality | Quality standards, validation and attestation for AIBOM data | `#project-aibom-integrity` |
| Policy | Regulatory mapping and policy recommendations | `#project-aibom-policy` |
| Content | Documentation, training material and articles | `#project-aibom-content` |
| Alliances (Collaboration) | Partnerships with projects, industry, academia and standards bodies | `#project-aibom-alliances` |
| Engagement (Promotion) | Outreach, events and community growth | `#project-aibom-engagement` |
| AgBOM (Securing Agentic AI) | Extending AIBOM to autonomous AI agents, their tools, permissions and actions | `#project-aibom-agbom` |

Details: [Workstreams tab](tab_workstreams) and [owaspaibom.org/workstreams](https://owaspaibom.org/workstreams/)

---

## Leadership

**Project Leaders**

- Aruneesh Salhotra ([aruneesh.salhotra@owasp.org](mailto:aruneesh.salhotra@owasp.org)): Project Lead; Policy, Alliances and Sponsorship workstreams
- Yuvaraj Govindarajulu ([yuvaraj.govindarajulu@owasp.org](mailto:yuvaraj.govindarajulu@owasp.org)): Project Co-Lead; Foundations workstream
- Sapna Paul ([sapna.paul@owasp.org](mailto:sapna.paul@owasp.org)): Project Leader; Integrity workstream

**Workstream Leads**

- Anmol Kumar: Policy
- Bakul Singhal: Threat Intel
- Jatinder Singh: Threat Intel
- Behnaz Karimi: AgBOM
- Sapna Paul: Integrity
- Dharmesh Vaya: Formats
- Martin Espinoza: Content

See [owaspaibom.org/leadership](https://owaspaibom.org/leadership/) for bios.

---

## Sponsors

Thank you to the organizations supporting the OWASP AIBOM Project:

- **Gold:** [ThreatReaper](https://threatreaper.ai/)
- **Silver:** [Manifest](https://www.manifestcyber.com/), [Codacy](https://codacy.com/), [Prediction Guard](https://predictionguard.com/)
- **Supporter:** [Usability Designs](https://usabilitydesigns.com/) (website design and hosting)

Interested in sponsoring?

- Review the [Sponsorship Deck](https://drive.google.com/file/d/1qwslKSQuAZoycjoARepHFprpr4Tkd6xV/view)
- Read more on the [Sponsorship tab](tab_sponsorship) or at [owaspaibom.org/sponsorship](https://owaspaibom.org/sponsorship/)
- Contact the project leaders (below)

---

## Get Involved

### Who Should Join

- **Security professionals**: CISOs, security architects, security engineers
- **AI practitioners**: data scientists, ML engineers, AI researchers
- **Governance leaders**: Chief AI Officers, CTOs, compliance officers
- **Regulators and standards bodies**: policy makers and standards organizations
- **Developers and vendors**: tool developers and platform providers

### How to Participate

1. Join OWASP Slack and the [`#project-aibom-community`](https://owasp.slack.com/archives/C07UZUAJTL4) channel (requires an [OWASP membership](https://owasp.glueup.com/organization/6727/memberships))
2. Fill out the [project membership form](https://forms.gle/RLqU7mP5zpFaMvkR9)
3. Join a workstream and attend the community calls
4. Watch past calls on [YouTube](https://www.youtube.com/@OWASPAIBOM) and read the [meeting minutes](https://owaspaibom.org/meeting-minutes/)
5. Contribute on [GitHub](https://github.com/OWASP/owasp-aibom)

---

## Resources

- Website: [owaspaibom.org](https://owaspaibom.org/)
- Whitepapers and releases: [owaspaibom.org/whitepapers](https://owaspaibom.org/whitepapers/)
- Blogs: [owaspaibom.org/blogs](https://owaspaibom.org/blogs/)
- Meeting minutes: [owaspaibom.org/meeting-minutes](https://owaspaibom.org/meeting-minutes/)
- Meeting recordings: [owaspaibom.org/meeting-recordings](https://owaspaibom.org/meeting-recordings/)
- Events: [owaspaibom.org/events](https://owaspaibom.org/events/)
- LinkedIn: [OWASP AI BOM](https://www.linkedin.com/company/owasp-ai-bom/)
- YouTube: [@OWASPAIBOM](https://www.youtube.com/@OWASPAIBOM)
- X: [@owaspaibom](https://x.com/owaspaibom)

---

## Contact Us

- **LinkedIn:** [OWASP AI BOM](https://www.linkedin.com/company/owasp-ai-bom/)
- **OWASP Slack:** [`#project-aibom-community`](https://owasp.slack.com/archives/C07UZUAJTL4)

### Project Leaders

- **Aruneesh Salhotra**, Project Lead: [aruneesh.salhotra@owasp.org](mailto:aruneesh.salhotra@owasp.org)
- **Yuvaraj Govindarajulu**, Project Co-Lead: [yuvaraj.govindarajulu@owasp.org](mailto:yuvaraj.govindarajulu@owasp.org)
- **Sapna Paul**, Project Leader: [sapna.paul@owasp.org](mailto:sapna.paul@owasp.org)

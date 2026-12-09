# Core Interview Narratives (2-Minute STAR Stories) — Franklin Diaz

> **Purpose:** Concise, practiced narratives for 15–30 minute informational chats (e.g., Google Office Hours) and behavioral/leadership interview rounds.

---

## 1. Excellence at Scale: 1B+ Events/Day Telemetry (Salesforce)
- **Situation:** Enterprise security detection required ingesting and analyzing massive log volumes across global infrastructure without dropping critical signals.
- **Task:** Build and operate a reliable, high-throughput telemetry and analytical pipeline capable of supporting real-time detection.
- **Action:** Co-architected distributed log collection pipelines (Python, Go, Kafka, Airflow) and automated multi-repository CI/CD and regression testing frameworks.
- **Result:** Reliably processed **over 1 billion security events per day**, establishing a durable foundation for enterprise-wide threat detection.

## 2. Governed Cloud & Federal Compliance: AWS FedRAMP High (Salesforce)
- **Situation:** Government cloud workloads required strict adherence to FedRAMP High controls while maintaining engineering velocity for analytical data pipelines.
- **Task:** Engineer and maintain data science pipelines in AWS GovCloud without compromising isolation, encryption, or auditability.
- **Action:** Enforced least-privilege IAM, KMS key lifecycle management, VPC network segmentation, and automated compliance/regression checks in CI/CD.
- **Result:** Delivered compliant, auditable data pipelines in a FedRAMP High GovCloud environment with repeatable deployment safety.

## 3. Executive Advisory & Breach Recovery Under Pressure (Palo Alto Networks)
- **Situation:** Enterprise customers experiencing active security incidents or architectural gaps needed rapid stabilization and a long-term zero-trust roadmap.
- **Task:** Serve as primary technical advisor to account teams and executive stakeholders to diagnose root causes and guide recovery.
- **Action:** Conducted architectural threat reviews, integrated Cortex XSIAM/XSOAR automated alerting, and delivered prioritized post-incident recovery roadmaps.
- **Result:** Enabled Fortune 500 teams to remediate active gaps under strict SLAs and transition from reactive firefighting to automated, repeatable cloud controls.

## 4. Multi-Cloud Standardization via IaC & GitOps (Palo Alto Networks)
- **Situation:** Customer cloud environments across AWS, GCP, Azure, and OCI suffered from inconsistent manual configurations and security drift.
- **Task:** Establish reusable, zero-trust infrastructure patterns that engineering teams could adopt across multiple cloud providers.
- **Action:** Designed modular Terraform automation and GitOps CI/CD pipelines (ArgoCD, Tekton) aligned with enterprise reference architectures.
- **Result:** Reduced configuration drift and gave cross-functional teams a self-service, compliant path to production.

## 5. AI Enablement & Emerging Agentic Security (PANW & Bitsmasher Lab)
- **Situation:** Engineering teams adopting foundation models and AI-assisted workflows lacked shared guardrails for runtime security and practical evaluation.
- **Task:** Upskill internal teams on AI security while researching safe patterns for autonomous agents and Model Context Protocol (MCP) servers.
- **Action:** Led weekly training initiatives on **Prisma AIRS** and Google Gemini workflows at PANW, and published hands-on research on agent isolation and credential protection (`bitsmasher.net`, BSides Colorado Springs 2025).
- **Result:** Accelerated safe AI adoption across teams and built deep, verifiable expertise in AI/agentic runtime security.

## 6. Knowledge Transfer, Mentorship & Humility (CU Denver & IU SDN Lab)
- **Situation:** Bridging complex production systems engineering with diverse audiences—from undergraduate students to senior enterprise engineers—requires clarity and patience.
- **Task:** Translate distributed systems, IT infrastructure, and security concepts into practical, approachable mental models.
- **Action:** Serve as Faculty Lecturer teaching *ISMG 2050* at CU Denver Business School (building on prior teaching/test architecture at Indiana University's SDN Lab) and lead community security events (BSides Indy, BSidesLV, BruCON CTF).
- **Result:** Strengthened cross-team communication, executive storytelling, and coaching skills—making complex architectures accessible to both technical and non-technical stakeholders.


## 7. Player-Coach Leadership on Mixed-Skill & Constrained Teams (PANW & IU SDN Lab)
- **Situation:** Enterprise security engagements and research testbeds frequently pair a small core engineering lead with non-coding domain specialists and part-time or matrixed contributors.
- **Task:** Deliver reliable, auditable software systems without creating bottlenecks or overloading split-capacity teammates.
- **Action:** Defined strict interface contracts and modular repository boundaries upfront, kept domain taxonomies and business rules in versioned Markdown/CSV tables owned by non-coding specialists, and led focused architecture/PR reviews to unblock contributors quickly.
- **Result:** Enabled cross-functional teams to ship production-grade automation and test harnesses predictably while maintaining high code quality and clear ownership.

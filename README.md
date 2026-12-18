# AI Diagnostic Platform — MVP 1.0

[Русская версия](README-RU.md)

**Evidence-based diagnostics for distributed systems.**

AI Diagnostic Platform is an independent engineering and research project focused on the diagnosis of complex technical systems. The current MVP focuses on Apache Kafka infrastructure and connected applications.

![Welcome Screen](media/welcome-screen.png)

## Product teaser

[▶ Watch the product teaser on LinkedIn](https://lnkd.in/p/dNiSqdNr)

## Beyond monitoring

Monitoring provides information about system behavior. Diagnostics investigates observed events, their interconnections and possible causes.

The platform separates verification of an observed event from verification of its cause. Diagnostic conclusions must not go beyond what the available evidence supports.

## Engineering principles

- **Contract-Driven Telemetry:** formalized requirements for diagnostic data.
- **Metric Coverage:** assessment of data availability and sufficiency.
- **Diagnostic Core:** deterministic analysis based on formalized rules and factual data.
- **Event Verification and Cause Verification:** independent verification of observed phenomena and their possible causes.

## MVP capabilities

- Apache Kafka connectivity and Prometheus integration.
- Engineering Cockpit, live topology and detailed consumer-group analysis.
- Autonomous diagnostic sessions, event history and reports.
- Diagnostic cases, engineering review and results export.

The current MVP produces diagnostic conclusions without external AI services or large language models. Their integration is a subject of future research.

## Platform interface

### Level 1 — Engineering Cockpit
System-wide overview of Kafka infrastructure, consumer lag,
telemetry availability and diagnostic status.

![Engineering Cockpit](media/Engineering-Cockpit-original-stitched.png)

### Level 2 — Live Topology

#### Live Topology — detail view
![Live Topology](media/Live_Topology.png)

Investigation of relationships between topics, partitions,
consumer groups and individual consumers.

![Live Topology](media/live-topology-level-2.png)

### Level 3 — Deep Consumer Analysis
Detailed analysis of consumer-group behavior, application
processing metrics and evidence-based diagnostic conclusions.

![Deep Consumer Analysis](media/deep-consumer-analysis-level-3.png)
## Research and methodology

The project seeks to investigate facts in their interconnections, change and development. Its research program addresses objective diagnostic criteria, data sufficiency, causal relationships, temporal boundaries of investigation, contradictions, formalization of knowledge, and the integration of neural networks into deterministic diagnostic architectures.

An overarching research direction is the algorithmic formalization of the dialectical method of cognition. Reproducible experiments and independent engineering evaluation are essential to testing the proposed methods and establishing their limits.

### Research publications

**Article 01 — Developing a Mathematical Framework for Dynamic Systems Diagnostics Based on the Formalization of Interactions Between Opposing Processes**

- [English version (PDF)](Research/AI_Diagnostic_Platform_Article_01_EN_v1.1.pdf)
- [Russian version (PDF)](Research/AI_Diagnostic_Platform_Article_01_RU_v1.1.pdf)

## Independent testing and collaboration

![MVP Release](media/Release.jpg)

Software engineers, system architects, DevOps and SRE specialists, distributed-systems specialists and researchers are invited to participate in independent testing and professional discussion.

The MVP distribution and full documentation are available to invited participants through a separate private repository. Access can be requested directly from the author.

## Author

**Ruslans Alijevs — Software Engineer**  
Platform concept and methodology author, software architect and developer.  
Riga, Latvia

[Connect with me on LinkedIn](https://www.linkedin.com/in/ruslans-alijevs-6a62a72ab/)

© 2026 Ruslans Alijevs. All rights reserved.

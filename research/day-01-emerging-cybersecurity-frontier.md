# Day 1 — The Emerging Cybersecurity Frontier

**Research theme:** Protecting the integrity, privacy, safety and trustworthiness of increasingly intelligent, biological, autonomous and interconnected systems.

**Status:** Foundational research dossier · v0.1 · 2026-12-21  
**Programme:** Cepheid  
**Scope note:** This document maps a research problem. It does not establish that a single universal security architecture is possible, nor that every domain requires the same controls.

## Executive abstract

Computing is increasingly embedded in systems that make consequential decisions, interact with the physical environment, process intimate human or biological information, and depend on complex networks of software, hardware, data, people and services. This creates security problems that cannot be understood solely as conventional enterprise IT protection.

The relevant change is not that traditional cybersecurity disappears. Confidentiality, integrity, availability, identity, access control, secure development and incident response remain essential. Rather, the consequences and boundaries of compromise are expanding. A compromised component may influence physical processes, medical care, biological research, autonomous decisions or safety-critical operations. Data may be sensitive not only because it is personal, but because it describes genetic relationships, neural activity, health status or biological processes. Autonomous systems may exercise delegated authority at machine speed and across organisational boundaries.

This dossier surveys AI and agentic systems, biological and genomic systems, neurotechnology, robotics and cyber-physical systems, connected healthcare, quantum-related security, and software/hardware supply chains. It identifies recurring threat classes while distinguishing domain-specific risks. It also challenges several tempting but premature conclusions: that AI agents necessarily require an entirely new identity paradigm; that BCIs can currently read arbitrary thoughts; that quantum computers imminently break deployed cryptography; that safety engineering is obsolete; or that one universal trust layer can address all these problems.

**Preliminary conclusion:** There is a coherent research problem around securing increasingly complex, adaptive and interconnected systems whose compromise can have digital, human, biological and physical consequences. Whether this problem warrants a shared infrastructure is an open research question. Common mechanisms may exist for identity, provenance, integrity, authorisation, attestation and audit, but their semantics, assurance requirements and acceptable failure modes differ substantially by domain.

## 1. Problem framing

### 1.1 What is changing?

Four shifts motivate this research:

1. **Greater autonomy:** software systems increasingly select actions, use tools, delegate tasks and operate with limited real-time human intervention.
2. **Deeper coupling to the physical and biological world:** digital systems increasingly sense, control or mediate vehicles, industrial processes, medical devices, laboratories and human-machine interfaces.
3. **More sensitive and inferential data:** genomic, neural, health, behavioural and multimodal data can reveal information beyond the original purpose for which it was collected.
4. **Complex dependency chains:** modern systems rely on third-party models, datasets, cloud services, firmware, chips, open-source components, sensors and operational processes.

These shifts interact, but should not be collapsed into one undifferentiated trend. Each requires its own evidence and threat model.

### 1.2 What is the emerging cybersecurity problem?

Working formulation:

> How should security engineering protect the confidentiality, integrity, availability, authorised operation and accountable behaviour of systems whose software, data, models, hardware, biological interfaces and physical actions are increasingly interconnected and consequential?

This formulation deliberately avoids presuming that trust infrastructure is the answer. It starts with security properties and operational consequences.

### 1.3 Distinguish related objectives

- **Cybersecurity:** protection of systems, networks, services and information against unauthorised access, use, disclosure, disruption, modification or destruction.
- **Privacy:** appropriate handling and control of information about people, including collection, inference, use, disclosure and retention.
- **Safety:** freedom from unacceptable risk of physical injury, damage or harm to health or the environment.
- **Reliability:** ability to perform required functions under stated conditions for a specified period.
- **Resilience:** ability to withstand, adapt to and recover from disruption.
- **Integrity:** protection against improper modification or destruction; in particular contexts this includes correctness and completeness.
- **Assurance:** justified confidence, supported by evidence, that stated requirements or claims have been met.
- **Trustworthiness:** the degree to which a system demonstrably possesses the properties needed for its intended context of use. It is context-dependent and should not be treated as a binary label.
- **Trust:** a relationship or decision to rely on an entity or system under uncertainty. Trust is not equivalent to proof, correctness or security.

A system can be secure but unsafe, reliable but vulnerable, privacy-preserving but unavailable, or authentic but malicious. These properties must be assessed separately and then considered together.

## 2. Technology frontier and security implications

### 2.1 AI systems and autonomous agents

**System characteristics:** machine-learning models, inference services, tool-using agents, memory stores, orchestration systems, retrieval pipelines, plugins, APIs and delegated credentials.

**Relevant attack surfaces:** training and fine-tuning data; model weights and artefacts; inference inputs and outputs; retrieval corpora; system prompts and policies; tool interfaces; identity and credential systems; agent-to-agent messages; plugins; logs; deployment infrastructure.

**Threats and failure modes:**
- Training-data poisoning and model supply-chain compromise.
- Prompt injection and instruction/data boundary confusion in tool-using systems.
- Excessive or confused-deputy permissions.
- Credential theft, delegation abuse and identity spoofing.
- Sensitive information disclosure through outputs, logs, memory or retrieval.
- Model extraction, inversion and membership inference in applicable settings.
- Unsafe tool calls, automation errors and uncontrolled action loops.
- Dependency compromise and malicious model or dataset updates.

**Important qualification:** Agent identity is not solved merely by assigning each agent a credential. A credential authenticates an entity or workload; it does not prove that its reasoning is correct, its outputs are safe, or its requested action is appropriate. Security design must bind identity to scoped authority, provenance, runtime policy, monitoring and revocation.

**Evidence status:** Prompt injection, data poisoning, model extraction and excessive agency are established research and engineering concerns. The severity and prevalence of particular agent-specific attacks vary by deployment and remain under active study.

### 2.2 Biological data, genomics and synthetic biology

**System characteristics:** sequencing instruments, genomic databases, clinical and research repositories, bioinformatics pipelines, laboratory information systems, automated laboratories, DNA synthesis and biological manufacturing workflows.

**Attack surfaces:** sample collection and labelling; chain of custody; sequencing equipment; instrument firmware; data pipelines; cloud repositories; access and consent systems; synthesis-order screening; laboratory automation; manufacturing controls; third-party suppliers.

**Threats and failure modes:**
- Exposure or re-identification of genomic information.
- Inference about relatives and populations from shared genetic data.
- Sample substitution, contamination or provenance loss.
- Manipulation of sequence files, analysis pipelines or research results.
- Compromise of laboratory automation or manufacturing control systems.
- Abuse of legitimate access and weak governance of sensitive datasets.

**Important qualification:** Cybersecurity of biological systems overlaps with, but is not identical to, biosafety and biosecurity. Digital controls can protect data and laboratory operations, but cannot alone establish that a biological material or procedure is safe. Claims about malicious DNA constructs or cyber-enabled biological harm require careful evidence and should not be presented as routine demonstrated attacks without sources.

### 2.3 Brain-computer interfaces and neurotechnology

**System characteristics:** neural sensors, signal acquisition, signal processing, decoding models, stimulation systems, implants, wearables, companion applications and cloud services.

**Attack surfaces:** sensors and electrodes; wireless links; firmware; mobile applications; decoding software; stored neural data; update mechanisms; clinical configuration; stimulation and control interfaces.

**Threats and failure modes:**
- Interception or unauthorised disclosure of neural data.
- Manipulation of recorded signals or decoding pipelines.
- Unauthorised control or alteration of device configuration.
- Unsafe or unintended stimulation or device operation.
- Inaccurate interpretation of neural signals in consequential settings.
- Inference of sensitive attributes from data, depending on modality and model capability.

**Important qualification:** Current BCIs do not provide general-purpose access to arbitrary thoughts. Capabilities vary substantially by modality, task, participant and clinical context. Security analysis must distinguish demonstrated capabilities from speculative future inference. The U.S. GAO identifies security and legal concerns, including interception of brain-signal data and potential harm from inaccurate signal-to-speech translation.

### 2.4 Robotics, autonomous vehicles and cyber-physical systems

**System characteristics:** sensors, actuators, embedded controllers, navigation systems, perception models, communications, safety controllers, remote operations and fleet-management platforms.

**Attack surfaces:** sensor inputs; positioning and timing; wireless communications; control networks; firmware; update services; maintenance ports; cloud control planes; third-party components; physical access.

**Threats and failure modes:**
- Sensor spoofing, manipulation or denial.
- Control-command injection and unauthorised actuation.
- Compromise of maintenance and update interfaces.
- Software and hardware supply-chain compromise.
- Unsafe interaction between autonomous decision-making and control systems.
- Common-mode failures across redundant components.
- Remote disruption of fleets or infrastructure.

**Important qualification:** Physical consequences make cyber-physical security especially consequential, but not every robot or vehicle is safety-critical. Risk depends on operating environment, autonomy, human proximity, control authority and the severity of failure.

### 2.5 Connected healthcare and medical devices

**System characteristics:** medical devices, hospital networks, clinical information systems, remote monitoring, imaging, software as a medical device and cloud-connected care services.

**Attack surfaces:** device firmware; clinical networks; wireless links; identity systems; remote maintenance; vendor updates; patient applications; data exchange; hospital supply chains.

**Threats and failure modes:** ransomware and service disruption; patient-data exposure; device manipulation; insecure remote access; delayed patching; unsafe dependencies; compromised clinical workflows.

Security controls must be evaluated alongside clinical safety, availability, usability and regulatory obligations. A security measure that makes a device unavailable at a critical moment can itself create patient risk.

### 2.6 Quantum technologies and cryptographic transition

This area needs careful separation:

- **Quantum computing and cryptography:** a sufficiently capable fault-tolerant quantum computer would threaten widely used public-key schemes based on factoring and discrete logarithms. This is a future capability, not a claim that current quantum computers can break deployed RSA or elliptic-curve cryptography at scale.
- **Post-quantum cryptography (PQC):** standardised quantum-resistant algorithms are available, and migration is an engineering and governance challenge involving inventories, protocol compatibility, cryptographic agility and long-lived data.
- **Quantum sensing and communication:** these technologies introduce specialised measurement, calibration, hardware, physical-layer and implementation-security questions. Their threat models must be developed from the actual device and deployment, not inferred from quantum computing headlines.

The “harvest now, decrypt later” concern is relevant to data whose confidentiality must survive into a future period when cryptographically relevant quantum computers may exist.

### 2.7 Software, hardware and data supply chains

The frontier systems above depend on shared suppliers and infrastructure: chips, firmware, operating systems, cloud platforms, open-source libraries, models, datasets, sensors and update services.

A compromised upstream dependency can undermine many downstream systems. Provenance and signed artefacts help establish origin and detect certain forms of modification, but provenance alone does not prove that an artefact is benign, safe or fit for purpose.

## 3. Cross-domain threat taxonomy

| Threat class | Typical targets | Security consequence |
|---|---|---|
| Confidentiality breach and inference | Genomic, neural, health, model and operational data | Exposure, re-identification, inference |
| Integrity compromise | Models, datasets, samples, sensor readings, firmware | Corrupted decisions or measurements |
| Identity and authority abuse | Agents, users, devices, services, operators | Unauthorised actions or impersonation |
| Supply-chain compromise | Models, chips, software, instruments, suppliers | Upstream compromise propagates downstream |
| Control-path compromise | Robots, medical devices, industrial systems | Unsafe or unauthorised operation |
| Availability disruption | Networks, hospitals, laboratories, infrastructure | Loss of essential service |
| Privacy misuse | Collection, linkage, retention and secondary use | Harm beyond direct data theft |
| Safety/security interaction | Actuators, clinical workflows, industrial processes | Physical harm or unsafe degraded modes |
| Audit and accountability failure | Autonomous workflows and distributed operations | Inability to reconstruct or assign responsibility |
| Cross-domain cascading failure | Shared cloud, identity, data or supplier dependencies | Systemic and correlated impact |

This taxonomy is a starting point, not a complete ontology. Threats should be tied to assets, actors, capabilities, attack paths, preconditions, consequences and mitigations in subsequent work.

## 4. Shared requirements and domain-specific requirements

### 4.1 Candidate recurring requirements

Across many domains, the following requirements recur, although not always in the same form:

- **Identity and authentication:** establish which entity, device, service or actor is participating.
- **Authorisation:** constrain what each entity may do, under which conditions and for how long.
- **Integrity:** detect or prevent unauthorised modification of data, software, models and commands.
- **Provenance:** record origin, transformation and custody where relevant.
- **Confidentiality and privacy:** limit disclosure and inappropriate inference.
- **Availability:** preserve essential functions or provide safe degraded operation.
- **Monitoring and auditability:** record security-relevant events and enable investigation.
- **Resilience and recovery:** contain compromise and restore safe operation.
- **Lifecycle security:** protect design, development, deployment, updates, maintenance and retirement.
- **Human and organisational accountability:** define responsibility, oversight, consent and recourse.

These are candidate common requirements, not evidence of a universal implementation.

### 4.2 Domain-specific requirements

| Domain | Requirements that need specialised treatment |
|---|---|
| AI and agents | Model/data evaluation, tool permission boundaries, delegated authority, runtime constraints, output and action monitoring |
| Genomics and biology | Consent, sample chain of custody, biological material provenance, privacy of relatives, laboratory process integrity, biosafety interfaces |
| Neurotechnology | Neural-data governance, stimulation safety, user agency, clinical oversight, modality-specific inference limits |
| Robotics and CPS | Physical safety constraints, control-system integrity, sensor validation, safe states, real-time response |
| Healthcare | Clinical availability, patient safety, device lifecycle controls, clinical workflow integration |
| Quantum/PQC | Cryptographic migration, algorithm agility, key lifecycle, implementation and side-channel assurance |
| Supply chains | Component provenance, build integrity, supplier assurance, update authenticity, vulnerability response |

## 5. What existing security models do and do not provide

The existence of a framework does not mean a domain is fully secured. Equally, a framework's scope limitation does not mean it is useless.

- **Zero Trust Architecture:** provides useful principles for resource-centric access, continuous evaluation and reduced implicit trust. It is not a complete solution for biological provenance, neural privacy, physical safety or AI correctness.
- **PKI and cryptographic identity:** support authentication, signatures and secure communication. They do not prove that an authenticated entity is trustworthy in every context.
- **Remote attestation and hardware roots of trust:** can provide evidence about device or software state under defined assumptions. They do not establish the correctness of application behaviour or eliminate compromised trust anchors.
- **Software supply-chain frameworks:** improve build provenance and integrity. They do not prove that source code is free of vulnerabilities or that a model is safe.
- **AI risk-management frameworks:** structure governance and risk management. They are not, by themselves, technical security protocols or proofs of model safety.
- **Functional safety standards:** address hazards and safety lifecycle requirements. Cyber adversaries can deliberately exploit dependencies and correlated failures that ordinary random-fault assumptions may not capture.
- **Privacy frameworks and cryptographic privacy tools:** can reduce exposure, but privacy guarantees depend on threat models, implementation, data access patterns and governance.

A key lesson from safety engineering is that redundancy assumptions can fail under common-mode or adversarial compromise. The Carnegie Mellon Software Engineering Institute discusses how a shared vulnerability can defeat duplicated components and why maintenance interfaces deserve security scrutiny.

## 6. Research hypotheses

These hypotheses are deliberately testable and may be rejected.

### H1 — Consequence expansion
As computing systems gain autonomy and become more tightly coupled to biological and physical processes, some cybersecurity failures will produce consequences beyond conventional data loss or IT service disruption.

**Evidence needed:** documented incidents, controlled experiments, hazard analyses and credible attack-path studies across domains.

**Potential falsifier:** evidence that the relevant deployments remain effectively isolated from consequential physical or biological processes, or that existing threat models already cover the material risks without meaningful extension.

### H2 — Shared security requirements
Several emerging domains will exhibit recurring requirements such as identity, integrity, provenance, authorisation, privacy, auditability and resilience.

**Evidence needed:** systematic comparison of domain standards, threat models and operational requirements.

**Potential falsifier:** a rigorous domain comparison showing that apparent similarities are superficial and do not yield reusable security properties or mechanisms.

### H3 — Context-dependent assurance
A security claim is meaningful only when bounded by a system, operating context, threat model, evidence quality and consequence of failure.

**Evidence needed:** comparison of assurance claims and failures across AI, healthcare, biological and cyber-physical systems.

**Potential falsifier:** a widely applicable assurance method that reliably establishes context-independent trustworthiness across materially different domains.

### H4 — Cross-domain dependencies create systemic risk
Shared infrastructure and suppliers can create correlated failure paths across otherwise distinct domains.

**Evidence needed:** dependency mapping, incident analysis and supply-chain studies.

**Potential falsifier:** evidence that critical dependencies are sufficiently isolated and failures do not materially propagate across the studied systems.

### H5 — Some mechanisms may compose across domains
Certain mechanisms, such as cryptographic signatures, scoped authorisation, provenance records and attestation, may be reusable as components in domain-specific assurance systems.

**Evidence needed:** interoperability tests and formal analysis of the semantics and limitations of these mechanisms in multiple domains.

**Potential falsifier:** domain-specific constraints make the mechanisms incompatible, unsafe or too costly to compose.

## 7. Critical corrections and cautions

1. **Do not claim that traditional security models have failed wholesale.** Many remain essential. The question is where their assumptions, coverage or assurance methods are insufficient.
2. **Do not claim that current BCIs can read arbitrary thoughts.** Neural data inference is modality- and task-dependent; distinguish demonstrated capability from projection.
3. **Do not claim that quantum computers currently break RSA/ECC.** The concern is future cryptanalytic capability and the need for timely migration.
4. **Do not equate agent identity with agent safety.** Authentication and authorisation are necessary but insufficient.
5. **Do not treat blockchain as a default provenance solution.** A ledger cannot establish truth at the point of data capture and may introduce privacy, governance and correction problems.
6. **Do not collapse cybersecurity, biosafety and biosecurity.** They interact but have distinct objectives, expertise and regulatory environments.
7. **Do not assume a universal trust infrastructure.** First demonstrate which claims, evidence types and mechanisms can be shared without weakening domain-specific assurance.

## 8. Initial research conclusions

The most defensible Day 1 conclusion is that the cybersecurity frontier is expanding in **scope, consequence, autonomy and interdependence**.

Three particularly important research dimensions emerge:

- **Protecting consequential action:** systems that can act on the world require stronger control of authority, state, command integrity and safe operation.
- **Protecting sensitive and inferential information:** genomic, neural and health data introduce privacy risks that extend beyond ordinary account or record confidentiality.
- **Protecting complex dependency chains:** models, data, devices, suppliers and services create supply-chain and systemic risks that cross organisational and domain boundaries.

These dimensions overlap but are not reducible to one another. A shared research programme is justified; a universal architecture is not yet justified.

## 9. Questions carried into Day 2

1. Which existing architectures already solve parts of these problems?
2. What assumptions do PKI, zero trust, hardware attestation, confidential computing, decentralised identity and supply-chain security make?
3. Where do these models fail, and where are they simply not designed to apply?
4. Which mechanisms are genuinely reusable across domains?
5. What is the difference between verifying an entity, verifying a claim, verifying a system state and assuring a system's behaviour?
6. What evidence would be required before proposing a cross-domain trust layer?

## 10. Evidence and source register

| ID | Source | Relevance | Evidence type and limitation |
|---|---|---|---|
| S1 | [U.S. GAO — Science & Tech Spotlight: Brain-Computer Interfaces (2022)](https://www.gao.gov/products/gao-22-106118) | BCI technology, security and legal concerns | Government technology assessment; identifies concerns, not proof of widespread exploitation |
| S2 | [CMU Software Engineering Institute — Safety Assurance Does Not Provide Software Assurance (2021)](https://www.sei.cmu.edu/blog/safety-assurance-does-not-provide-software-assurance/) | Cybersecurity and safety distinctions; common-mode failures; maintenance interfaces | Engineering analysis; examples illustrate principles, not a universal claim about all safety systems |
| S3 | [NIST — Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) | Standardisation and migration context | Primary standards source; does not imply a cryptographically relevant quantum computer currently exists |
| S4 | [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) | Resource-centric access and zero-trust principles | Normative guidance for enterprise architecture; not a universal safety or trust framework |
| S5 | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | AI risk governance and trustworthiness | Risk-management framework; not a technical agent identity protocol |
| S6 | [W3C Verifiable Credentials Data Model](https://www.w3.org/TR/vc-data-model-2.0/) | Verifiable claims and credential exchange | Technical specification; credential validity does not prove the truth of every claim |
| S7 | [SLSA — Supply-chain Levels for Software Artifacts](https://slsa.dev/spec/) | Software build provenance and supply-chain integrity | Technical framework; scope is software artefacts, not complete system safety |
| S8 | [IETF Remote Attestation Procedures (RATS) Architecture, RFC 9334](https://www.rfc-editor.org/rfc/rfc9334) | Attester, verifier and relying-party model | Standards-track architecture; assurance depends on evidence, appraisal policy and implementation |
| S9 | [Springer — Genomic privacy and security in the era of artificial intelligence and quantum computing (2025)](https://doi.org/10.1007/s10791-025-09627-w) | Genomic privacy and inference risks | Peer-reviewed review; secondary source, claims should be traced to primary studies before relying on specifics |

### Evidence classification used in this dossier

- **Established finding:** supported by strong, repeatable evidence or broad technical consensus.
- **Deployed practice:** used in operational systems, with scope and limitations.
- **Published proposal:** documented in research or technical literature, not necessarily validated at scale.
- **Cepheid hypothesis:** a proposition to be tested.
- **Unverified assumption:** plausible but not yet adequately supported.
- **Open question:** evidence is incomplete, contested or unavailable.

## 11. Glossary

- **Agentic AI:** AI systems able to pursue goals through multi-step actions, often using tools or delegated authority.
- **Attestation:** evidence about the state or identity of a system component, evaluated under specified assumptions.
- **Biosecurity:** prevention of biological risks, including misuse, loss, theft or unauthorised access to biological materials and information.
- **Biosafety:** practices and controls intended to prevent accidental exposure or release of biological hazards.
- **BCI:** brain-computer interface; a system that measures or stimulates neural activity to enable interaction with an external device.
- **Cyber-physical system:** a system in which computation and networking interact with physical processes.
- **Genomic privacy:** protection against inappropriate disclosure or inference from genetic information.
- **Integrity:** protection against improper modification or destruction of information or systems.
- **PQC:** post-quantum cryptography; cryptographic algorithms designed to resist attacks by quantum computers.
- **Provenance:** recorded origin, history and transformations of an artefact, dataset, component or sample.
- **Remote attestation:** a process for obtaining and evaluating evidence about a remote system's state.
- **Resilience:** capacity to withstand, adapt to and recover from disruption.
- **Trustworthiness:** demonstrated suitability of a system for a specified context and set of requirements.

## 12. Day 1 boundary and next step

Day 1 establishes the problem landscape and a set of hypotheses. It does not rank commercial opportunities, design a product, or assert that a universal trust infrastructure is inevitable.

**Day 2 will examine existing security and trust architectures in depth**, including PKI, zero-trust architecture, hardware roots of trust, remote attestation, confidential computing, decentralised identity, software supply-chain assurance and relevant safety/security frameworks. The objective is to identify what already works, what does not, and whether genuine cross-domain gaps remain.


# Day 2 — Existing Security and Trust Architectures

**Research theme:** What existing security architectures already solve, where their boundaries lie, and whether a demonstrable cross-domain gap remains.

**Status:** Foundational research dossier · v0.1 · 2026-12-21  
**Programme:** Cepheid  
**Relationship to Day 1:** Day 1 mapped the emerging cybersecurity problem. Day 2 examines established architectures and standards before proposing anything new.

> **Research discipline:** A framework is not a failure because it does not solve a problem outside its scope. This dossier distinguishes design scope, deployment limitations, known failure modes and genuine research gaps. It does not assume a universal trust architecture is needed.

## Executive synthesis

The existing security landscape is not an empty field waiting for a universal replacement. It is a substantial ecosystem of complementary mechanisms, protocols, standards and operational practices.

Public-key infrastructure (PKI), identity and access management, zero-trust architecture, capability-based security, hardware roots of trust, remote attestation, trusted execution environments, verifiable credentials, software supply-chain frameworks, privacy-enhancing cryptography, post-quantum cryptography and sector-specific safety/security standards each solve identifiable parts of the problem.

The central finding from this review is that **the mechanisms are complementary, but their claims are not interchangeable**:

- A certificate can bind a public key to an identity under a certification policy; it does not prove that the subject is safe or competent.
- An access token can express delegated authority; it does not prove that the action requested is safe.
- A signed software artefact can be authenticated; it does not prove the software is free of vulnerabilities.
- A bill of materials can describe components and dependencies; it does not prove that every component is benign or that the inventory is complete.
- A hardware attestation can provide evidence about measured platform state; it does not prove that the approved workload is correct or free of exploitable flaws.
- A verifiable credential can protect claims against tampering and support issuer/holder/verifier exchange; it does not guarantee the truth of the issuer's claim.
- Confidential computing can protect data in use within a defined trusted execution boundary; it does not automatically protect availability, all I/O paths, or the workload from its own malicious code.
- Zero-knowledge proofs can establish a mathematical statement without revealing its witness; they do not make an incorrectly formulated statement true.

This distinction is critical to Cepheid. A common vocabulary of identity, evidence, integrity, provenance, authority and verification may be useful, but the meaning and acceptable assurance of each claim must be specified by domain and context.

**Preliminary conclusion:** There is a strong case for researching how existing mechanisms can be composed and evaluated across complex systems. There is not yet sufficient evidence to justify building a new universal trust layer. The more defensible research direction is to identify composability gaps, semantic mismatches, assurance gaps, lifecycle problems and cross-domain dependencies that existing frameworks leave unresolved.

## 1. Evaluation method

Each architecture is assessed against the following questions:

1. What problem was it designed to solve?
2. What entities, assets and relationships does it model?
3. What evidence does it generate or consume?
4. What security properties can it support?
5. What assumptions and trust anchors does it depend on?
6. What does it explicitly not establish?
7. What are its known limitations or failure modes?
8. Where can it be reused in emerging domains?
9. What would be needed to compose it with other mechanisms?

The labels below are used throughout:

- **Established standard/specification:** a published standards document or protocol.
- **Deployed practice:** a mechanism widely used operationally, though deployment quality varies.
- **Published guidance/framework:** a structured approach that may be voluntary or sector-specific.
- **Research proposition:** a candidate approach that needs validation.
- **Cepheid hypothesis:** a proposition we intend to test.

## 2. Architecture-by-architecture analysis

### 2.1 Public-key infrastructure and certificate ecosystems

**Primary references:** IETF RFC 5280; NIST SP 800-57.

**Problem addressed:** Establishing cryptographic bindings between public keys and named subjects, supporting authentication, digital signatures and secure communications.

**Core model:** A certification authority (CA) signs certificates. Relying parties validate certificate chains against configured trust anchors, policy, validity periods and revocation/status information. Certificate revocation lists and online status mechanisms address cases where a certificate should no longer be accepted.

**What it provides:**
- Public-key authentication under a certificate policy.
- Digital signature verification.
- Scalable trust delegation through certificate hierarchies.
- Support for secure transport and machine identity.

**What it does not prove:**
- That a certificate subject is benevolent.
- That a device is uncompromised.
- That a signed message is factually correct.
- That a software artefact is safe.
- That a person or machine is authorised for every requested action.

**Trust dependencies and failure modes:**
- CA and trust-anchor compromise or mis-issuance.
- Weak certificate validation or name constraints.
- Private-key theft and inadequate key protection.
- Revocation propagation delay and inconsistent relying-party behaviour.
- Poor certificate lifecycle and inventory management.
- Incorrect mapping between a cryptographic identity and a real-world entity.

**Emerging-domain relevance:** Strong for devices, services, agents, medical equipment, research instruments and supply-chain actors. It is a foundational identity and signature mechanism, not a complete trustworthiness system.

**Research observation:** A cryptographic identity is only one input to a context-specific authorisation and assurance decision.

### 2.2 Identity and access management; delegated authorisation

**Primary references:** NIST SP 800-63-4 (2025); IETF RFC 9700 (2025).

**Problem addressed:** Establishing who or what is requesting access, authenticating the claimant, and expressing what a subject may access or do.

**Core model:** Identity proofing and enrollment establish an account or subscriber identity; authentication verifies control of an authenticator; federation conveys assertions between independently administered parties; authorisation evaluates requested access under policy. OAuth 2.0 is an authorisation framework, not an authentication protocol by itself. OpenID Connect adds an identity layer to OAuth 2.0.

**What it provides:**
- Authentication assurance levels and lifecycle guidance.
- Federation between identity providers and relying parties.
- Delegated, scoped access tokens.
- Protocol-level security practices and mitigations.

**What it does not prove:**
- That the authenticated subject's intent is benign.
- That a requested action is safe.
- That a token's scope is appropriate to the real-world consequences.
- That an AI agent's output or decision is correct.

**Trust dependencies and failure modes:**
- Identity-provider compromise.
- Phishing, session theft and token replay.
- Overly broad scopes and long-lived credentials.
- Confused-deputy behaviour and unsafe delegation chains.
- Inadequate revocation or failure to propagate policy changes.
- Human identity proofing assumptions applied inappropriately to non-human workloads.

**Emerging-domain relevance:** Highly relevant to agent identity, machine-to-machine access, cloud workloads, medical systems and research platforms. The key unresolved design question is how to bind a machine identity to short-lived, purpose-limited authority and accountable delegation.

**Critical distinction:** Authentication answers a question about identity or authenticator control. Authorisation answers a question about permitted actions. Neither alone establishes safety.

### 2.3 Zero-trust architecture

**Primary reference:** NIST SP 800-207 (2020).

**Problem addressed:** Reducing implicit trust based on network location or asset ownership and protecting individual resources rather than relying on a trusted internal perimeter.

**Core model:** Access to a resource is evaluated using subject, device, policy and contextual information. Authentication and authorisation are discrete functions performed before a session is established. The architecture includes policy decision and enforcement functions.

**What it provides:**
- Resource-centric access control.
- Reduced dependence on network perimeter assumptions.
- Continuous policy evaluation concepts.
- Useful guidance for hybrid, cloud and remote-access environments.

**What it does not prove:**
- Correctness of data or model outputs.
- Safety of physical actions.
- Biological sample provenance.
- Privacy-preserving data processing by itself.
- Integrity of every device firmware or sensor measurement.

**Trust dependencies and failure modes:**
- Incorrect policy decisions or stale identity/context signals.
- Compromised policy engines or enforcement points.
- Excessive complexity and poor segmentation.
- Availability dependence on central policy infrastructure.
- Treating policy compliance as proof of system correctness.

**Emerging-domain relevance:** Useful for protecting agent tools, cloud services, clinical systems, laboratory networks and operational technology when adapted to availability, latency and safety constraints.

**Critical correction:** Zero trust does not mean “trust nothing” in the literal sense. It means avoiding implicit access based solely on network location or ownership and evaluating access under policy. The framework is an architecture model, not a universal theory of trust.

### 2.4 Capability-based security and least privilege

**Foundational reference:** Capability-security literature; object-capability systems and capability-based operating-system designs.

**Problem addressed:** Limiting authority by giving a subject an unforgeable reference or capability that grants specific rights to a specific object.

**Core model:** Possession of a capability conveys defined authority. Capabilities can be attenuated, delegated or confined depending on the system design. Least privilege is the broader principle of granting only the authority necessary for a task.

**What it provides:**
- Fine-grained authority.
- Reduced ambient authority.
- Natural support for constrained delegation.
- Potentially strong containment between components.

**What it does not prove:**
- That the capability holder will use authority correctly.
- That the object or service is safe.
- That the task itself is appropriate.
- That authority can always be revoked easily after delegation; revocation depends on implementation patterns.

**Failure modes and dependencies:**
- Authority leakage through capability transfer.
- Excessive initial grants.
- Confused-deputy problems where components act with authority users did not intend.
- Revocation and lifecycle complexity.
- Bugs in reference monitors, kernels or capability-management logic.

**Emerging-domain relevance:** Particularly promising for agent tool access, robotics commands, laboratory automation and microservice permissions. Agents should not inherit broad ambient credentials simply because a workflow needs one narrow action.

**Research question:** Can a common delegation model express authority consistently across agents, devices, instruments and human operators while preserving domain-specific safety constraints?

### 2.5 Hardware roots of trust, secure boot and measured boot

**Primary references:** Trusted Computing Group TPM 2.0 specifications; NIST SP 800-193 (2018).

**Problem addressed:** Establishing a hardware-backed foundation for key protection, platform measurement, firmware integrity and recovery.

**Core model:** A hardware security component such as a TPM protects keys and records measurements in platform configuration registers. Secure boot enforces an authorised boot chain; measured boot records measurements for later appraisal. NIST SP 800-193 organises firmware resiliency around protection, detection and recovery.

**What it provides:**
- Protected key storage and cryptographic operations.
- Boot-chain measurement and integrity evidence.
- Support for device identity and remote attestation.
- Firmware protection, tamper detection and recovery guidance.

**What it does not prove:**
- That measured software is free of vulnerabilities.
- That the operating system or workload behaves correctly after boot.
- That all peripherals, sensors or attached devices are included.
- That a system is safe for its operational context.

**Trust dependencies and failure modes:**
- Compromised or flawed firmware below the root of trust.
- Weak manufacturing and provisioning processes.
- Vulnerable update and recovery mechanisms.
- Incomplete measurement coverage.
- Stale reference values or weak verifier policy.
- Physical attacks and implementation-specific weaknesses.

**Emerging-domain relevance:** Important for edge AI, medical devices, industrial controllers, robotics, research instruments and infrastructure nodes. The physical and lifecycle constraints of devices must be considered, particularly where field updates are difficult.

### 2.6 Remote attestation and IETF RATS

**Primary reference:** IETF RFC 9334 (2023).

**Problem addressed:** Allowing one party to evaluate evidence about another system's state before deciding whether to interact with it or release resources.

**Core model:** RATS describes roles including an Attester, Verifier and Relying Party. The Attester produces Evidence; the Verifier appraises it under policy and may produce an Attestation Result; a Relying Party uses that result in its own decision.

**What it provides:**
- A role-based architecture for evidence generation and appraisal.
- Separation between evidence collection and relying-party policy.
- Processor- and protocol-neutral concepts.
- A foundation for remote platform-state evaluation.

**What it does not prove:**
- That the evidence covers every relevant component.
- That a measured workload is free of vulnerabilities.
- That the workload's outputs are correct.
- That the verifier's reference values and policy are appropriate.
- That the relying party's decision is safe.

**Trust dependencies and failure modes:**
- Attester hardware and firmware.
- Evidence freshness and anti-replay protection.
- Verifier integrity and reference-value governance.
- Attestation policy quality.
- Trust-anchor and certificate lifecycle.
- Incomplete evidence and false confidence from narrow measurement scope.

**Emerging-domain relevance:** Potentially important for cloud agents, confidential workloads, edge devices, medical equipment and robotic controllers. However, the appraisal policy must understand the domain-specific meaning of an acceptable state.

**Key insight:** Attestation can establish evidence about a bounded state. It is not a general-purpose proof of trustworthiness.

### 2.7 Trusted execution environments and confidential computing

**Primary references:** Confidential Computing Consortium terminology; vendor-specific threat models, including published CPU/GPU confidential-computing documentation.

**Problem addressed:** Protecting data and code while in use by isolating execution within a hardware-supported trusted execution environment (TEE).

**Core model:** A workload runs inside an isolated execution boundary. Hardware-backed attestation provides evidence about the environment and its measured components. A data owner or verifier can release secrets only when the environment meets an explicit policy.

**What it provides:**
- Protection of selected data in use.
- Isolation from some privileged infrastructure components.
- Attestation-driven key release.
- New options for processing sensitive data on shared infrastructure.

**What it does not prove:**
- Availability against a hostile infrastructure operator.
- Security of all I/O, storage, networking or attached devices.
- Correctness of approved workload code.
- Immunity to all side-channel, implementation or hardware vulnerabilities.
- Protection from malicious code running inside the enclave.

**Trust dependencies and failure modes:**
- CPU/GPU vendor and hardware security architecture.
- TCB size and vulnerability management.
- Attestation service and verifier.
- Reference measurements and key-release policy.
- Side channels, rollback, debugging and configuration mistakes.
- Workload and application vulnerabilities.

**Emerging-domain relevance:** Potentially useful for genomic analysis, healthcare workloads, AI model protection and cross-organisation computation. It does not replace privacy governance or secure application design.

**Critical distinction:** Confidential computing is a technical isolation mechanism. It is not a blanket guarantee that the operator, workload or data use is trustworthy.

### 2.8 Decentralised identity and verifiable credentials

**Primary reference:** W3C Verifiable Credentials Data Model v2.0 (Recommendation, 15 May 2025).

**Problem addressed:** Expressing claims made by an issuer in a structured, portable form that a holder can present to a verifier.

**Core model:** Issuer, holder and verifier roles. A credential contains claims and is secured against tampering using a suitable securing mechanism. Ecosystems can support selective disclosure and privacy-related features depending on the chosen cryptographic and protocol design.

**What it provides:**
- Structured, interoperable claim representation.
- Holder-mediated presentation.
- Cryptographic protection against certain forms of tampering.
- Potentially privacy-preserving presentation patterns.

**What it does not prove:**
- That the issuer's original claim was true.
- That the issuer was competent or authorised to make that claim.
- That the credential remains current without status/lifecycle mechanisms.
- That every verifier will interpret the claim consistently.

**Trust dependencies and failure modes:**
- Issuer governance and key management.
- Credential status and revocation.
- Wallet security and holder consent.
- Schema and semantics interoperability.
- Correlation and privacy leakage through identifiers or presentations.
- Centralisation hidden in issuer registries, status services or governance.

**Emerging-domain relevance:** Potential for device certifications, laboratory qualifications, supply-chain claims, clinical credentials and agent capability assertions. It is only useful when issuers, claims, schemas and relying-party policies are well governed.

### 2.9 Software and AI supply-chain assurance

**Primary references:** SLSA specifications; CISA 2025/2026 SBOM guidance; SPDX 3.0 / ISO/IEC 5962:2026; CycloneDX / ECMA-424.

**Problem addressed:** Improving visibility into software composition, build processes, provenance and dependencies so consumers can assess supply-chain risks.

**Core mechanisms:**
- Software bills of materials (SBOMs) describe software components and relationships.
- Hardware bills of materials and AI/ML bills of materials extend inventory ideas to other artefacts.
- Build provenance records how an artefact was produced.
- Signed attestations help consumers verify origin and integrity.
- Vulnerability exploitability exchange and related formats help contextualise known vulnerabilities.

**What it provides:**
- Component inventory and dependency visibility.
- Evidence about build processes and artefact provenance.
- Better vulnerability triage and supplier communication.
- A basis for policy and procurement requirements.

**What it does not prove:**
- That a component is vulnerability-free.
- That all dependencies are disclosed or correctly identified.
- That a build process is safe merely because it is documented.
- That a model's training data, behaviour or outputs are trustworthy.
- That provenance establishes the truth or quality of source data.

**Trust dependencies and failure modes:**
- Incomplete or stale inventories.
- Untrusted build infrastructure.
- Misleading provenance or compromised signing keys.
- Weak supplier identity and disclosure incentives.
- Ambiguous component identifiers.
- Lack of operational processes to act on SBOM findings.

**Emerging-domain relevance:** Especially important for AI models and datasets, medical devices, robotics, laboratory instruments and embedded systems. A broader BOM vocabulary may help, but model, dataset, firmware and physical-component provenance require different semantics.

### 2.10 Privacy-enhancing technologies

**Primary references:** NIST Privacy-Enhancing Cryptography programme.

**Mechanisms:**
- **Zero-knowledge proofs:** prove a mathematical statement without revealing the secret witness.
- **Secure multiparty computation:** compute a function over private inputs held by multiple parties under a defined adversary model.
- **Fully homomorphic encryption:** compute over encrypted data without first exposing plaintext to the computation provider.
- **Private set intersection and private information retrieval:** support specific query and matching tasks with reduced disclosure.

**What they provide:** Reduced data exposure for carefully specified tasks, with formal security properties under stated assumptions.

**What they do not prove:** That the underlying data was lawfully collected, that the query is ethical, that outputs cannot leak sensitive information, or that an incorrect claim becomes true through cryptographic proof.

**Failure modes and trade-offs:**
- Incorrect or incomplete threat models.
- Leakage through outputs, metadata, access patterns or repeated queries.
- Implementation errors and side channels.
- Performance, cost and usability constraints.
- Governance failures outside the cryptographic protocol.

**Emerging-domain relevance:** Genomic research, cross-institutional health analytics, neural-data processing and privacy-preserving identity assertions. Suitability depends heavily on computation type, scale and threat model.

### 2.11 Post-quantum cryptography and cryptographic agility

**Primary references:** NIST FIPS 203, FIPS 204, FIPS 205; NIST PQC migration programme.

**Problem addressed:** Replacing vulnerable public-key cryptographic mechanisms with algorithms designed to resist attacks by sufficiently capable quantum computers.

**Current standards position:** NIST published FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) on 13 August 2024. NIST's transition programme provides migration context and timelines. This is a present-day migration and lifecycle issue, not evidence that current quantum computers can break deployed RSA or elliptic-curve cryptography at scale.

**What it provides:**
- Standardised quantum-resistant key establishment and signature algorithms.
- A basis for inventory, transition and interoperability planning.
- A reason to design cryptographic agility into long-lived systems.

**What it does not prove:**
- That an implementation is secure against all side channels or misuse.
- That every protocol and certificate ecosystem is already migrated.
- That hybrid deployments are automatically correct.
- That cryptographic migration solves identity, privacy, safety or provenance problems.

**Emerging-domain relevance:** Long-lived medical, industrial, biological research and infrastructure data may require confidentiality over long periods. Embedded devices create difficult upgrade and lifecycle constraints.

### 2.12 Sector-specific cybersecurity and safety frameworks

**Primary reference:** ISA/IEC 62443 series; IEC explanatory material.

Industrial automation and control systems have constraints that differ from enterprise IT: safety, availability, real-time behaviour, equipment lifetime, maintenance windows and physical consequences. IEC 62443 addresses security across IACS lifecycle, including asset owners, suppliers and service providers.

**What it provides:** Sector-oriented risk management, security requirements and lifecycle practices for industrial automation and control environments.

**What it does not provide:** A universal solution for all autonomous or biological systems. It is not a substitute for medical-device, aviation, automotive, laboratory or biological safety requirements where those apply.

**Research implication:** A universal security model must not erase domain-specific engineering constraints. The architecture should integrate with existing sector standards rather than replace them without evidence.

## 3. Comparative matrix

| Architecture | Main claim supported | Principal trust dependency | Does not establish |
|---|---|---|---|
| PKI / X.509 | Key-to-identity binding under policy | CA, trust anchors, key protection | Benevolence, safety, factual correctness |
| IAM / OAuth / federation | Authentication and delegated access | Identity provider, token issuer, policy | Safe intent or correct action |
| Zero Trust | Resource access evaluated by policy | Policy decision and enforcement components | Correctness, safety, provenance |
| Capability security | Possession of narrowly scoped authority | Capability creation, confinement and revocation | Safe use of granted authority |
| TPM / secure and measured boot | Platform key protection and boot measurements | Hardware root, firmware and provisioning | Runtime correctness or vulnerability-free code |
| RATS | Evidence appraisal about system state | Attester, verifier, reference values, policy | General behavioural trustworthiness |
| TEE / confidential computing | Isolation and data-in-use protection in a defined boundary | CPU/GPU hardware, TCB, attestation and release policy | Availability, application correctness, all side channels |
| Verifiable credentials | Tamper-evident presentation of issuer claims | Issuer, schema, keys, status and verifier policy | Truth of the original claim |
| SBOM / SLSA / provenance | Component inventory and build-origin evidence | Producer, build system, signing keys, consumer process | Absence of vulnerabilities or malicious behaviour |
| Privacy-enhancing cryptography | Defined computation/proof with reduced disclosure | Protocol assumptions, implementation, keys | Lawful collection or ethical use |
| PQC | Resistance to specified quantum cryptanalytic classes | Algorithm, implementation, key management | Overall system security |
| IEC 62443 | Sector-specific IACS cybersecurity processes and requirements | Asset owner, suppliers, lifecycle processes | Universal safety or cross-domain assurance |

## 4. Cross-domain applicability

Legend: **H** = strong potential applicability; **M** = conditional applicability; **S** = specialised adaptation required. This is a qualitative research judgement, not a measured score.

| Mechanism | AI agents | Genomics / biology | BCI / neurotech | Robotics / CPS | Healthcare | Quantum transition |
|---|---:|---:|---:|---:|---:|---:|
| PKI and certificates | H | H | H | H | H | H |
| IAM and delegated authorisation | H | H | H | H | H | M |
| Zero trust | H | M | M | M | H | M |
| Capability security | H | M | H | H | M | M |
| Hardware roots / measured boot | H | H | H | H | H | M |
| Remote attestation | H | M | M | H | M | M |
| Confidential computing | H | H | M | M | H | M |
| Verifiable credentials | H | H | M | H | H | M |
| SBOM / provenance | H | H | H | H | H | H |
| Privacy-enhancing cryptography | H | H | H | M | H | M |
| PQC migration | H | H | H | H | H | H |
| IEC 62443 | M | M | S | H | M | S |

**Interpretation:** Reuse does not mean identical semantics. A device certificate, a clinical credential, a biological sample provenance record and an AI model attestation are not equivalent claims. They may share cryptographic formats or verification infrastructure while requiring different issuers, evidence, lifecycle controls and acceptance policies.

## 5. Failure and limitation taxonomy

1. **Identity-to-trust overreach:** treating an authenticated entity as safe or reliable.
2. **Integrity-to-correctness overreach:** assuming signed or untampered content is true.
3. **Provenance-to-quality overreach:** treating origin history as evidence of quality or safety.
4. **Attestation-to-behaviour overreach:** inferring runtime correctness from measured configuration.
5. **Policy-to-safety overreach:** assuming access-policy compliance makes an action safe.
6. **Central trust-anchor concentration:** a compromised CA, identity provider, verifier or update authority can have broad impact.
7. **Incomplete evidence:** important components, suppliers, data transformations or physical interfaces are not measured.
8. **Revocation and lifecycle gaps:** stale credentials, keys, reference values or component inventories remain accepted.
9. **Semantic interoperability failure:** two systems exchange a claim but interpret its meaning or assurance differently.
10. **Common-mode compromise:** redundant systems share software, suppliers, keys or update channels.
11. **Privacy leakage through verification:** metadata, identifiers or repeated presentations expose sensitive relationships.
12. **Operational mismatch:** controls that are acceptable in enterprise IT may be unsafe or unavailable in real-time, clinical or industrial environments.
13. **Governance and accountability gaps:** no clear owner is responsible for issuer quality, verifier policy, incident response or remediation.
14. **Cryptographic transition risk:** long-lived systems cannot inventory, replace or validate algorithms and keys in a controlled manner.

## 6. Trust-anchor and dependency analysis

Most architectures depend on other systems and organisations. The trust chain is therefore not eliminated; it is moved, constrained, distributed or made more explicit.

| Architecture | Critical anchors / dependencies | Questions to investigate |
|---|---|---|
| PKI | Root CAs, intermediate CAs, HSMs, registration authorities, revocation services | Who authorises issuers? How are compromised roots removed? |
| IAM / federation | Identity providers, authenticators, token issuers, policy engines | How are delegation, token theft and account recovery controlled? |
| Zero trust | Policy decision points, identity/device signals, enforcement points | What happens when the policy engine is unavailable or compromised? |
| Capabilities | Kernel/reference monitor, capability issuer, delegation and revocation logic | Can authority escape its intended object or task? |
| TPM / measured boot | Silicon, TPM firmware, platform firmware, provisioning and reference measurements | Who establishes the initial measurement baseline? |
| RATS | Attester, evidence format, verifier, reference values and appraisal policy | Who validates verifier policy and freshness? |
| TEE | Hardware vendor, TCB, attestation service, key-release service, workload | Which components are in and out of the trusted computing base? |
| Credentials | Issuer, issuer keys, schemas, status service, wallet, verifier | How are claim quality and issuer competence evaluated? |
| Supply-chain provenance | Build platform, signing identities, source repositories, suppliers, consumers | Can the build environment or provenance generator be compromised? |
| PETs | Cryptographic assumptions, implementation, key holders, query policy | What leaks through outputs, metadata and repeated queries? |
| PQC | Algorithm implementations, libraries, protocols, key inventory, device lifecycle | How can migrations be tested and rolled back safely? |

**Preliminary observation:** A distributed architecture is not automatically decentralised in its effective governance. A system may distribute data while relying on one dominant issuer, verifier, root key, vendor update service or policy authority. We must analyse both technical topology and actual control.

## 7. What is already reusable?

The following are credible candidates for composable primitives, subject to domain-specific validation:

- Cryptographic signatures and authenticated channels.
- Scoped and time-bounded authorisation.
- Key lifecycle, rotation and revocation.
- Hardware-backed measurements and attestation.
- Verifiable statements and credential exchange.
- Component inventory and provenance records.
- Policy evaluation and auditable decision records.
- Privacy-preserving proofs and computation.
- Incident response and recovery mechanisms.

The following are not generic primitives without further semantic work:

- Safety acceptance criteria.
- Biological sample authenticity and chain of custody.
- Neural-data privacy and consent.
- Model behavioural assurance.
- Clinical fitness for use.
- Physical actuator safety.
- Acceptable risk thresholds and human accountability.

This distinction may become central to Cepheid: **shared mechanisms may be technically reusable while the claims they support remain domain-specific.**

## 8. Research hypotheses and falsification tests

### H1 — Composability gap

Existing architectures can be composed, but there are recurring gaps in expressing, transporting and evaluating cross-domain assurance claims.

**Test:** Build representative workflows involving an AI agent, an attested device, a signed software artefact and a domain-specific policy. Identify missing semantics, evidence and lifecycle controls.

**Falsifier:** Existing standards and implementations already compose these claims with sufficient interoperability, assurance and governance for the chosen use cases.

### H2 — Semantic mismatch

A major barrier to cross-domain security is not the absence of cryptographic mechanisms, but inconsistent meanings of identity, integrity, provenance, authority and acceptable state.

**Test:** Compare claims and appraisal policies across AI, genomic research, BCI and robotics use cases.

**Falsifier:** The same claim schema and appraisal semantics work reliably across the selected domains without domain-specific extensions or loss of meaning.

### H3 — Evidence quality is a limiting factor

A verifier's decision is bounded by the quality, freshness, completeness and provenance of the evidence it receives.

**Test:** Analyse attestation and provenance chains, including compromised issuers, incomplete measurements and stale reference values.

**Falsifier:** Evidence appraisal remains robust under realistic missing, stale and compromised evidence conditions without additional mechanisms.

### H4 — Trust-anchor governance is a systemic dependency

Even technically distributed systems can remain dependent on concentrated issuer, verifier, root-key or update authority governance.

**Test:** Map governance and control dependencies for PKI, RATS, credentials, TEEs and software provenance ecosystems.

**Falsifier:** The studied ecosystems provide effective, independent and resilient governance without material concentration or correlated failure.

### H5 — Domain-specific assurance cannot be collapsed into a universal score

A single numerical trust score may conceal different evidence types, risk tolerances and safety consequences.

**Test:** Compare whether assurance claims for a medical device, a model, a genomic sample and an industrial controller can be meaningfully aggregated.

**Falsifier:** A validated common scoring method preserves decision quality and interpretability across all selected domains.

## 9. Day 2 conclusions

1. Existing security architectures already provide many of the mechanisms Cepheid might otherwise be tempted to reinvent.
2. No reviewed mechanism establishes universal trustworthiness. Each supports bounded claims under assumptions.
3. Composability is a more defensible research target than immediate replacement of existing standards.
4. The largest apparent gaps are at boundaries: translating claims between domains, validating evidence quality, governing trust anchors, managing lifecycle and preserving domain-specific safety requirements.
5. The next phase should test concrete cross-domain workflows rather than design an abstract universal layer.

**Working judgement:** Cepheid should initially investigate an interoperability and assurance problem, not declare a new trust protocol or infrastructure category.

## 10. Priority questions for Day 3

1. Which emerging domains have the most consequential and poorly addressed security boundaries?
2. What evidence exists of real attacks or operational failures at the intersection of AI, biological systems, autonomous systems and physical infrastructure?
3. Which common dependencies create cross-domain systemic risk?
4. How do AI agents acquire, delegate, use and lose authority in practice?
5. How can biological and neural data provenance be verified without exposing sensitive information?
6. What assurance evidence is required before an autonomous system can safely act on physical infrastructure?
7. Where do existing standards conflict, overlap or leave unaddressed interfaces?
8. Which candidate research problems are both technically tractable and genuinely under-served?

## 11. Source register and bibliography

The sources below are primary standards, official technical guidance or specifications wherever possible. Publication date and status are included where verified. A standard's existence does not imply universal adoption or effective implementation.

### Identity, PKI and authorisation

**S1.** IETF, *RFC 5280 — Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile* (2008).  
https://www.rfc-editor.org/rfc/rfc5280

**S2.** NIST, *SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management: Part 1 — General* (2020).  
https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final

**S3.** NIST, *SP 800-63-4 — Digital Identity Guidelines* (final, July 2025).  
https://csrc.nist.gov/pubs/sp/800/63/4/final

**S4.** NIST, *SP 800-63C-4 — Digital Identity Guidelines: Federation and Assertions* (final, July 2025).  
https://csrc.nist.gov/pubs/sp/800/63/c/4/final

**S5.** IETF, *RFC 9700 — Best Current Practice for OAuth 2.0 Security* (January 2025).  
https://www.rfc-editor.org/rfc/rfc9700

### Zero trust, hardware roots and attestation

**S6.** NIST, *SP 800-207 — Zero Trust Architecture* (August 2020).  
https://csrc.nist.gov/pubs/sp/800/207/final

**S7.** Trusted Computing Group, *TPM 2.0 Library Specification*. The TCG specification page identifies Version 185 (March 2026) and an errata release dated October 2026. Verify the exact revision and errata before implementation.  
https://www.trustedcomputinggroup.org/resources/documents/tpm-library-specification

**S8.** NIST, *SP 800-193 — Platform Firmware Resiliency Guidelines* (May 2018).  
https://csrc.nist.gov/pubs/sp/800/193/final

**S9.** IETF, *RFC 9334 — Remote ATtestation procedureS (RATS) Architecture* (January 2023).  
https://www.rfc-editor.org/rfc/rfc9334

**S10.** Confidential Computing Consortium, *Common Terminology for Confidential Computing* (2023).  
https://confidentialcomputing.io/wp-content/uploads/sites/10/2023/03/Common-Terminology-for-Confidential-Computing.pdf

**S11.** NVIDIA, *Confidential Computing Trust and Threat Model* (vendor-specific operational documentation; consult the version matching the actual hardware and deployment).  
https://docs.nvidia.com/confidential-computing/virtual-machines/threat-model

### Credentials and supply-chain assurance

**S12.** W3C, *Verifiable Credentials Data Model v2.0* (W3C Recommendation, 15 May 2025).  
https://www.w3.org/TR/2025/REC-vc-data-model-2.0-20250515/

**S13.** OpenSSF, *Supply-chain Levels for Software Artifacts (SLSA) Specification*.  
https://slsa.dev/spec/

**S14.** CISA and partners, *2025 Minimum Elements for a Software Bill of Materials* (2025).  
https://www.cisa.gov/resources-tools/resources/2025-minimum-elements-software-bill-materials-sbom

**S15.** CISA and international partners, *2026 Minimum Elements for a Software Bill of Materials* (29 July 2026).  
https://www.cisa.gov/sites/default/files/2025-08/2025_CISA_SBOM_Minimum_Elements.pdf  
Note: the 2026 release announcement is available at https://content.govdelivery.com/accounts/USDHSCISA/bulletins/422a7eb. Verify the linked document version; do not cite the 2025 PDF as though it were the 2026 edition.

**S16.** ISO/IEC, *ISO/IEC 5962:2026 — Information technology — SPDX Specification V3.0* (1 December 2026).  
https://webstore.iec.ch/en/publication/118344

**S17.** OWASP / Ecma International, *CycloneDX Bill of Materials Specification (ECMA-424)*.  
https://github.com/CycloneDX/specification

### AI assurance, privacy and cryptography

**S18.** NIST, *AI 100-2e2023 — Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* (January 2024).  
https://csrc.nist.gov/pubs/ai/100/2/e2023/final

**S19.** NIST, *AI 600-1 — Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile* (26 July 2024).  
https://doi.org/10.6028/NIST.AI.600-1

**S20.** NIST, *Privacy-Enhancing Cryptography — Zero-Knowledge Proofs*.  
https://csrc.nist.gov/projects/pec/zkproof

**S21.** NIST, *Privacy-Enhancing Cryptography — FHE, MPC and related tools*.  
https://csrc.nist.gov/projects/pec

**S22.** NIST, *FIPS 203 — Module-Lattice-Based Key-Encapsulation Mechanism Standard* (13 August 2024).  
https://csrc.nist.gov/pubs/fips/203/final

**S23.** NIST, *FIPS 204 — Module-Lattice-Based Digital Signature Standard* (13 August 2024).  
https://csrc.nist.gov/pubs/fips/204/final

**S24.** NIST, *FIPS 205 — Stateless Hash-Based Digital Signature Standard* (13 August 2024).  
https://csrc.nist.gov/pubs/fips/205/final

**S25.** NIST, *Post-Quantum Cryptography Standardization and Migration*.  
https://csrc.nist.gov/projects/post-quantum-cryptography

### Sector-specific security

**S26.** ISA, *ISA/IEC 62443 Series of Standards for Industrial Automation and Control Systems Security*.  
https://www.isa.org/standards/isa-62443-series-of-standards

**S27.** IEC, *Understanding IEC 62443* (26 February 2021).  
https://www.iec.ch/blog/understanding-iec-62443

## 12. Source limitations and verification notes

- Vendor threat models are useful for understanding a specific implementation, but they are not neutral proof that the product is secure.
- Standards describe intended requirements or protocol behaviour; implementation and governance quality determine operational outcomes.
- The SLSA project publishes evolving specifications and implementation guidance. Always pin a version when assessing a concrete system.
- SBOM formats describe inventories and relationships; inventory completeness and consumer response remain operational problems.
- Credential specifications secure representations and exchanges; issuer quality and claim truth remain separate questions.
- NIST privacy-enhancing cryptography pages describe classes of mechanisms; selecting one requires a concrete functionality and adversary model.
- Quantum-resistant algorithms address particular cryptanalytic threats; they do not replace secure key management or application security.
- The 2026 CISA SBOM announcement and its associated document version should be checked before using it as a normative source. The bibliography deliberately records this verification caveat.

## 13. Day 2 exit criterion

Day 2 is complete when we can explain, for each relevant architecture:
- The precise claim it supports.
- The evidence it requires.
- The assumptions and trust anchors it depends on.
- The threats it mitigates and does not mitigate.
- Its lifecycle and governance limitations.
- The conditions under which it can be composed with another architecture.

**Day 3 should not begin by inventing a solution. It should map domain-specific threat models and real-world security requirements in greater depth, then select representative cross-domain workflows for testing the Day 2 hypotheses.**

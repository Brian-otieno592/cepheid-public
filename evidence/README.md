# Cepheid Evidence Register

This register separates sourced claims from analysis and hypotheses. Add an entry for each material claim in future dossiers.

| ID | Claim or topic | Classification | Source | Scope / limitation | Status |
|---|---|---|---|---|---|
| E-001 | BCI systems raise security concerns including interception of brain-signal data | Government assessment | [GAO-22-106118](https://www.gao.gov/products/gao-22-106118) | Concern identified; not evidence of widespread real-world attacks | Initial |
| E-002 | Inaccurate BCI signal translation could have consequential legal or medical implications | Government assessment of researcher concerns | [GAO-22-106118](https://www.gao.gov/products/gao-22-106118) | Potential risk, not a demonstrated routine failure | Initial |
| E-003 | Redundancy can fail to protect against common-mode cyber compromise | Engineering analysis | [CMU SEI](https://www.sei.cmu.edu/blog/safety-assurance-does-not-provide-software-assurance/) | Depends on shared vulnerabilities and architecture | Initial |
| E-004 | Maintenance interfaces can create security exposure | Engineering analysis | [CMU SEI](https://www.sei.cmu.edu/blog/safety-assurance-does-not-provide-software-assurance/) | Context-specific; assess each system | Initial |
| E-005 | NIST has published PQC standards and migration guidance | Standards / deployed transition activity | [NIST PQC project](https://csrc.nist.gov/projects/post-quantum-cryptography) | Does not imply current quantum computers can break deployed public-key cryptography | Initial |
| E-006 | Zero-trust architecture provides an enterprise resource-access model | Standards guidance | [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) | Not a complete solution for physical safety or biological provenance | Initial |
| E-007 | AI RMF provides a voluntary framework for managing AI risks | Standards guidance | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Not a complete technical security architecture | Initial |
| E-008 | Verifiable credentials provide a model for expressing and verifying claims | Technical specification | [W3C VC Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) | Validity and issuer authenticity do not guarantee claim truth | Initial |
| E-009 | SLSA specifies controls for software supply-chain integrity | Technical framework | [SLSA](https://slsa.dev/spec/) | Software artefact scope; does not establish overall system safety | Initial |
| E-010 | Remote attestation defines roles and architecture for evidence appraisal | IETF RFC | [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334) | Depends on trust anchors, evidence quality and appraisal policy | Initial |
| H-001 | Consequence expansion is a defining trend in emerging cybersecurity | Cepheid hypothesis | Day 1 synthesis | Needs domain-specific incident and risk evidence | To test |
| H-002 | Several emerging domains share a subset of security requirements | Cepheid hypothesis | Day 1 synthesis | Similar vocabulary may conceal different semantics | To test |
| H-003 | Some security mechanisms may compose across domains | Cepheid hypothesis | Day 1 synthesis | Requires formal and practical validation | To test |

## Evidence handling rules

1. Prefer primary sources: standards, peer-reviewed original studies, official technical reports and specifications.
2. Record title, authoring organisation, publication date, stable URL or DOI, and access date when practical.
3. Distinguish a source's finding from our interpretation of it.
4. Do not promote vendor claims or speculative scenarios to established findings.
5. Record contradictory evidence and limitations.
6. Update or withdraw claims when better evidence appears.
